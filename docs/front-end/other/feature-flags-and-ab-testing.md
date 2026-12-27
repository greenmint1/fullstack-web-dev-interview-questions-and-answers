# Feature Flags and A/B Testing Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The code examples target current front-end and Node.js SDKs: OpenFeature (`@openfeature/web-sdk`, `@openfeature/react-sdk`, `@openfeature/server-sdk`), LaunchDarkly's JavaScript client SDK v4 (`@launchdarkly/js-client-sdk`), GrowthBook (`@growthbook/growthbook`) and Unleash (`unleash-proxy-client`). The statistics answers use plain formulas that work with any experiment tool.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a feature flag?](#1-what-is-a-feature-flag)
- [2: What is A/B testing?](#2-what-is-ab-testing)
- [3: How is a feature flag different from a plain config value?](#3-how-is-a-feature-flag-different-from-a-plain-config-value)
- [4: What are the main types of feature flags?](#4-what-are-the-main-types-of-feature-flags)
- [5: What is the difference between a boolean flag and a multivariate flag?](#5-what-is-the-difference-between-a-boolean-flag-and-a-multivariate-flag)
- [6: What is a kill switch?](#6-what-is-a-kill-switch)
- [7: What is a release flag and when should you remove it?](#7-what-is-a-release-flag-and-when-should-you-remove-it)
- [8: What is the difference between a permission flag and a release flag?](#8-what-is-the-difference-between-a-permission-flag-and-a-release-flag)
- [9: What is a control group and a variant in an A/B test?](#9-what-is-a-control-group-and-a-variant-in-an-ab-test)
- [10: What is a hypothesis in an A/B test?](#10-what-is-a-hypothesis-in-an-ab-test)
- [11: What is a primary metric and a guardrail metric?](#11-what-is-a-primary-metric-and-a-guardrail-metric)
- [12: What is an evaluation context in a feature flag SDK?](#12-what-is-an-evaluation-context-in-a-feature-flag-sdk)
- [13: What is the default value in a flag call and why does it matter?](#13-what-is-the-default-value-in-a-flag-call-and-why-does-it-matter)
- [14: What is the difference between client-side and server-side flag evaluation?](#14-what-is-the-difference-between-client-side-and-server-side-flag-evaluation)
- [15: What is a targeting rule?](#15-what-is-a-targeting-rule)
- [16: What is a percentage rollout?](#16-what-is-a-percentage-rollout)
- [17: What is sticky bucketing?](#17-what-is-sticky-bucketing)
- [18: What is a bucketing key?](#18-what-is-a-bucketing-key)
- [19: How should you name feature flags?](#19-how-should-you-name-feature-flags)
- [20: What is a holdout group?](#20-what-is-a-holdout-group)
- [21: What is statistical significance in an A/B test?](#21-what-is-statistical-significance-in-an-ab-test)
- [22: What is a p-value in plain words?](#22-what-is-a-p-value-in-plain-words)
- [23: Why do you calculate sample size before an A/B test?](#23-why-do-you-calculate-sample-size-before-an-ab-test)
- [24: What is an A/A test?](#24-what-is-an-aa-test)
- [25: What is a novelty effect?](#25-what-is-a-novelty-effect)
- [26: What is OpenFeature?](#26-what-is-openfeature)
- [27: What is a provider in OpenFeature?](#27-what-is-a-provider-in-openfeature)
- [28: What is the difference between a flag service and a flag SDK?](#28-what-is-the-difference-between-a-flag-service-and-a-flag-sdk)
- [29: How do you enable a flag only for internal users?](#29-how-do-you-enable-a-flag-only-for-internal-users)
- [30: What is flag debt?](#30-what-is-flag-debt)
- [31: What is flicker when using feature flags in the UI?](#31-what-is-flicker-when-using-feature-flags-in-the-ui)
- [32: How can a cookie keep a visitor in the same variant?](#32-how-can-a-cookie-keep-a-visitor-in-the-same-variant)
- [33: How would you write a simple on or off check in JavaScript?](#33-how-would-you-write-a-simple-on-or-off-check-in-javascript)
- [34: What is a canary release?](#34-what-is-a-canary-release)
- [35: What is dark launching?](#35-what-is-dark-launching)
- [36: What is progressive delivery?](#36-what-is-progressive-delivery)
- [37: What is the difference between a feature flag and a feature branch?](#37-what-is-the-difference-between-a-feature-flag-and-a-feature-branch)
- [38: How are flag values usually stored?](#38-how-are-flag-values-usually-stored)
- [39: What is a developer override?](#39-what-is-a-developer-override)
- [40: What is a segment in a flag system?](#40-what-is-a-segment-in-a-flag-system)
- [41: What is an exposure event?](#41-what-is-an-exposure-event)
- [42: What is the difference between a user and a session as a unit of randomization?](#42-what-is-the-difference-between-a-user-and-a-session-as-a-unit-of-randomization)
- [43: What is a variant in a multivariate test?](#43-what-is-a-variant-in-a-multivariate-test)
- [44: What is a conversion event?](#44-what-is-a-conversion-event)
- [45: What is the default state of a flag when the service is unreachable?](#45-what-is-the-default-state-of-a-flag-when-the-service-is-unreachable)
- [46: How do you find out which variant a user saw?](#46-how-do-you-find-out-which-variant-a-user-saw)
- [47: What does it mean to ramp up a flag?](#47-what-does-it-mean-to-ramp-up-a-flag)
- [48: What is a rollback in the context of flags?](#48-what-is-a-rollback-in-the-context-of-flags)
- [49: What is the purpose of a flag key?](#49-what-is-the-purpose-of-a-flag-key)
- [50: How should a flag differ between environments?](#50-how-should-a-flag-differ-between-environments)

### Moderate Questions (51-100)

- [51: How does hash-based bucketing work?](#51-how-does-hash-based-bucketing-work)
- [52: Why should the hash include the flag key?](#52-why-should-the-hash-include-the-flag-key)
- [53: What is a sample ratio mismatch?](#53-what-is-a-sample-ratio-mismatch)
- [54: How do you check for a sample ratio mismatch?](#54-how-do-you-check-for-a-sample-ratio-mismatch)
- [55: What is a fixed-horizon test?](#55-what-is-a-fixed-horizon-test)
- [56: Why is peeking at results and stopping early a problem?](#56-why-is-peeking-at-results-and-stopping-early-a-problem)
- [57: What is sequential testing?](#57-what-is-sequential-testing)
- [58: What is a minimum detectable effect?](#58-what-is-a-minimum-detectable-effect)
- [59: What is a multi-armed bandit, and how does it differ from an A/B test?](#59-what-is-a-multi-armed-bandit-and-how-does-it-differ-from-an-ab-test)
- [60: What are the security trade-offs of client-side flag evaluation?](#60-what-are-the-security-trade-offs-of-client-side-flag-evaluation)
- [61: How do you bootstrap a client-side SDK with server values?](#61-how-do-you-bootstrap-a-client-side-sdk-with-server-values)
- [62: How do you avoid flicker in a React app?](#62-how-do-you-avoid-flicker-in-a-react-app)
- [63: What is the OpenFeature client and API split?](#63-what-is-the-openfeature-client-and-api-split)
- [64: How do you set context in OpenFeature for the web?](#64-how-do-you-set-context-in-openfeature-for-the-web)
- [65: What is the difference between getBooleanValue and getBooleanDetails in OpenFeature?](#65-what-is-the-difference-between-getbooleanvalue-and-getbooleandetails-in-openfeature)
- [66: How do you use OpenFeature hooks?](#66-how-do-you-use-openfeature-hooks)
- [67: How do you use OpenFeature in React?](#67-how-do-you-use-openfeature-in-react)
- [68: How do you read a flag in the LaunchDarkly JavaScript SDK?](#68-how-do-you-read-a-flag-in-the-launchdarkly-javascript-sdk)
- [69: How do you react to flag changes in the LaunchDarkly client?](#69-how-do-you-react-to-flag-changes-in-the-launchdarkly-client)
- [70: What is the difference between GrowthBook isOn and getFeatureValue?](#70-what-is-the-difference-between-growthbook-ison-and-getfeaturevalue)
- [71: How do you set up GrowthBook in the browser?](#71-how-do-you-set-up-growthbook-in-the-browser)
- [72: How do you set up Unleash with the proxy client in the browser?](#72-how-do-you-set-up-unleash-with-the-proxy-client-in-the-browser)
- [73: What is the difference between isEnabled and getVariant in Unleash?](#73-what-is-the-difference-between-isenabled-and-getvariant-in-unleash)
- [74: How do you update the context in Unleash after login?](#74-how-do-you-update-the-context-in-unleash-after-login)
- [75: How do you evaluate flags in an Express server?](#75-how-do-you-evaluate-flags-in-an-express-server)
- [76: How do you evaluate flags in an edge function with cookies?](#76-how-do-you-evaluate-flags-in-an-edge-function-with-cookies)
- [77: How do you do an A/B test on server-rendered pages without flicker?](#77-how-do-you-do-an-ab-test-on-server-rendered-pages-without-flicker)
- [78: How do you clean up stale flags in a codebase?](#78-how-do-you-clean-up-stale-flags-in-a-codebase)
- [79: How do you find flags that are no longer used in code?](#79-how-do-you-find-flags-that-are-no-longer-used-in-code)
- [80: What problems come from nested flags?](#80-what-problems-come-from-nested-flags)
- [81: How do you test code behind a flag?](#81-how-do-you-test-code-behind-a-flag)
- [82: How do you keep flag checks out of business logic?](#82-how-do-you-keep-flag-checks-out-of-business-logic)
- [83: Does a client-side flag replace server authorization?](#83-does-a-client-side-flag-replace-server-authorization)
- [84: What is a prerequisite flag?](#84-what-is-a-prerequisite-flag)
- [85: How do you roll out a flag to users in one region only?](#85-how-do-you-roll-out-a-flag-to-users-in-one-region-only)
- [86: How do you keep a percentage rollout consistent across devices?](#86-how-do-you-keep-a-percentage-rollout-consistent-across-devices)
- [87: What is a mutually exclusive experiment group?](#87-what-is-a-mutually-exclusive-experiment-group)
- [88: How do you handle a test that spans several pages?](#88-how-do-you-handle-a-test-that-spans-several-pages)
- [89: What is a guardrail alert?](#89-what-is-a-guardrail-alert)
- [90: What is the difference between a one-sided and a two-sided test?](#90-what-is-the-difference-between-a-one-sided-and-a-two-sided-test)
- [91: What is the multiple comparisons problem?](#91-what-is-the-multiple-comparisons-problem)
- [92: What is the Bonferroni correction?](#92-what-is-the-bonferroni-correction)
- [93: How do you roll back a flag safely?](#93-how-do-you-roll-back-a-flag-safely)
- [94: How do you handle a flag that changes during a user's session?](#94-how-do-you-handle-a-flag-that-changes-during-a-users-session)
- [95: How do you keep flags typed in TypeScript?](#95-how-do-you-keep-flags-typed-in-typescript)
- [96: How do you handle a flag service that is slow to respond?](#96-how-do-you-handle-a-flag-service-that-is-slow-to-respond)
- [97: What is the unit of randomization and why does it matter?](#97-what-is-the-unit-of-randomization-and-why-does-it-matter)
- [98: What is interference between experiments?](#98-what-is-interference-between-experiments)
- [99: How do you handle identity changes in experiments, such as logged-out to logged-in?](#99-how-do-you-handle-identity-changes-in-experiments-such-as-logged-out-to-logged-in)
- [100: What are the trade-offs of building a flag system in-house versus buying one?](#100-what-are-the-trade-offs-of-building-a-flag-system-in-house-versus-buying-one)

### Advanced Questions (101-150)

- [101: How does a flag engine decide the value for a request?](#101-how-does-a-flag-engine-decide-the-value-for-a-request)
- [102: How do SDKs get flag updates?](#102-how-do-sdks-get-flag-updates)
- [103: How does a streaming SDK recover from a dropped connection?](#103-how-does-a-streaming-sdk-recover-from-a-dropped-connection)
- [104: What is the difference between remote and local flag evaluation?](#104-what-is-the-difference-between-remote-and-local-flag-evaluation)
- [105: How do you ship flag rules to the edge safely?](#105-how-do-you-ship-flag-rules-to-the-edge-safely)
- [106: How do you make a flag system highly available?](#106-how-do-you-make-a-flag-system-highly-available)
- [107: How do you validate flag definitions before they go live?](#107-how-do-you-validate-flag-definitions-before-they-go-live)
- [108: How do you write a server-side flag client with a cache in Node.js?](#108-how-do-you-write-a-server-side-flag-client-with-a-cache-in-nodejs)
- [109: What is CUPED?](#109-what-is-cuped)
- [110: How do you compute a z-test for two conversion rates?](#110-how-do-you-compute-a-z-test-for-two-conversion-rates)
- [111: How do you compute a confidence interval for the difference in means?](#111-how-do-you-compute-a-confidence-interval-for-the-difference-in-means)
- [112: What is Bayesian A/B testing?](#112-what-is-bayesian-ab-testing)
- [113: What is the false discovery rate?](#113-what-is-the-false-discovery-rate)
- [114: What are the pitfalls of segment analysis?](#114-what-are-the-pitfalls-of-segment-analysis)
- [115: What is Simpson's paradox in experiments?](#115-what-is-simpsons-paradox-in-experiments)
- [116: How do you run experiments on ranking or recommendation systems?](#116-how-do-you-run-experiments-on-ranking-or-recommendation-systems)
- [117: Why does the delta method matter for ratio metrics?](#117-why-does-the-delta-method-matter-for-ratio-metrics)
- [118: How do you handle skewed metrics such as revenue?](#118-how-do-you-handle-skewed-metrics-such-as-revenue)
- [119: How do you analyze experiments with network effects?](#119-how-do-you-analyze-experiments-with-network-effects)
- [120: What is switchback testing?](#120-what-is-switchback-testing)
- [121: How can a global flag client leak data between requests in SSR?](#121-how-can-a-global-flag-client-leak-data-between-requests-in-ssr)
- [122: How does an OpenFeature provider work internally?](#122-how-does-an-openfeature-provider-work-internally)
- [123: How does OpenFeature merge evaluation context?](#123-how-does-openfeature-merge-evaluation-context)
- [124: How do you handle multi-tenant flags with per-tenant overrides?](#124-how-do-you-handle-multi-tenant-flags-with-per-tenant-overrides)
- [125: How do you keep experiment assignment the same on the server and the client?](#125-how-do-you-keep-experiment-assignment-the-same-on-the-server-and-the-client)
- [126: How do you keep client-side flag payloads small?](#126-how-do-you-keep-client-side-flag-payloads-small)
- [127: How do you roll back a rollout automatically when metrics drop?](#127-how-do-you-roll-back-a-rollout-automatically-when-metrics-drop)
- [128: How do flags help with database schema changes?](#128-how-do-flags-help-with-database-schema-changes)
- [129: How do you secure a flag management system?](#129-how-do-you-secure-a-flag-management-system)
- [130: How do you avoid personal data in flag contexts and analytics?](#130-how-do-you-avoid-personal-data-in-flag-contexts-and-analytics)
- [131: How do ad blockers and privacy tools affect client-side experiments?](#131-how-do-ad-blockers-and-privacy-tools-affect-client-side-experiments)
- [132: How do you cache a personalized page at the CDN with flags?](#132-how-do-you-cache-a-personalized-page-at-the-cdn-with-flags)
- [133: How do you test that bucketing is fair?](#133-how-do-you-test-that-bucketing-is-fair)
- [134: How do you pass flag context across microservices?](#134-how-do-you-pass-flag-context-across-microservices)
- [135: How do you detect flag drift between environments?](#135-how-do-you-detect-flag-drift-between-environments)
- [136: What does an experiment assignment service need?](#136-what-does-an-experiment-assignment-service-need)
- [137: Why does exposure logging need deduplication?](#137-why-does-exposure-logging-need-deduplication)
- [138: How do you handle a targeting change during a running experiment?](#138-how-do-you-handle-a-targeting-change-during-a-running-experiment)
- [139: How do you change traffic allocation during a running experiment?](#139-how-do-you-change-traffic-allocation-during-a-running-experiment)
- [140: What is the difference between sticky assignment in storage and a deterministic hash?](#140-what-is-the-difference-between-sticky-assignment-in-storage-and-a-deterministic-hash)
- [141: A flag rollout dropped checkout conversion by 5 percent, but the metric takes two days to update. What do you do?](#141-a-flag-rollout-dropped-checkout-conversion-by-5-percent-but-the-metric-takes-two-days-to-update-what-do-you-do)
- [142: The flag service is down during a traffic spike. What is your fallback plan?](#142-the-flag-service-is-down-during-a-traffic-spike-what-is-your-fallback-plan)
- [143: You inherit 300 stale flags. How do you clean them up safely?](#143-you-inherit-300-stale-flags-how-do-you-clean-them-up-safely)
- [144: Two experiments both change the checkout button. How do you handle it?](#144-two-experiments-both-change-the-checkout-button-how-do-you-handle-it)
- [145: A product manager wants to call a test a winner on day three because the result is significant. What do you say?](#145-a-product-manager-wants-to-call-a-test-a-winner-on-day-three-because-the-result-is-significant-what-do-you-say)
- [146: The app flickers after hydration in a single-page app. How do you fix it?](#146-the-app-flickers-after-hydration-in-a-single-page-app-how-do-you-fix-it)
- [147: The same user sees different flag values on phone and laptop. What is the likely cause?](#147-the-same-user-sees-different-flag-values-on-phone-and-laptop-what-is-the-likely-cause)
- [148: How do you handle flags in a service worker or an offline progressive web app?](#148-how-do-you-handle-flags-in-a-service-worker-or-an-offline-progressive-web-app)
- [149: How do you measure and reduce the cost of flags?](#149-how-do-you-measure-and-reduce-the-cost-of-flags)
- [150: How would you design a feature flag system for a team of 50 engineers?](#150-how-would-you-design-a-feature-flag-system-for-a-team-of-50-engineers)

---

# Easy Questions (1-50)

## 1: What is a feature flag?

A feature flag is a switch in code that turns a piece of behavior on or off without a new deploy. The code checks the flag at runtime, and the flag value comes from a config file, a database or a flag service. Teams use flags to ship code early, roll features out slowly and turn things off fast when they break.

## 2: What is A/B testing?

A/B testing shows two or more versions of something to different groups of users at random, then compares a success metric such as sign-ups or clicks. Group A usually gets the current version (the control) and group B gets the new one (the variant). The goal is to measure whether the change causes a difference, not just whether the numbers moved.

## 3: How is a feature flag different from a plain config value?

A config value is usually fixed for a whole deploy or environment. A feature flag can change for each user or request, based on rules such as country, plan type or a percentage of traffic. Flags also need a way to change at runtime without a restart, and they often need an audit trail of who changed what.

## 4: What are the main types of feature flags?

Common types are release flags (hide unfinished work until it is ready), experiment flags (split traffic for A/B tests), operational flags or kill switches (turn off a heavy feature under load) and permission flags (enable a feature for certain customers or plans). Each type has a different lifespan. Release and experiment flags should be removed after use, while permission flags can stay for years.

## 5: What is the difference between a boolean flag and a multivariate flag?

A boolean flag has two outcomes, on or off, or true or false. A multivariate flag returns one value from a set, such as a string, number or JSON object. Multivariate flags are useful for tests with more than two options, like three checkout layouts or a set of button colors.

## 6: What is a kill switch?

A kill switch is a flag that turns off a feature quickly when it causes problems in production. It is usually set up as a simple on or off flag with a default of on, so the feature can be disabled without a deploy. Teams often put kill switches around new integrations, expensive queries and third-party calls.

## 7: What is a release flag and when should you remove it?

A release flag hides a feature while the team builds and tests it, so the code can be merged to the main branch before launch. Once the feature is fully rolled out and stable, the flag and the old code path should be removed. Leaving release flags in the code for months is the most common source of flag debt.

## 8: What is the difference between a permission flag and a release flag?

A release flag is temporary and aims to reduce deploy risk. A permission flag is part of the product, for example a feature only available on an enterprise plan or to beta testers. Permission flags are long-lived, so they need proper ownership and should not be treated like temporary release switches.

## 9: What is a control group and a variant in an A/B test?

The control group sees the current experience, and the variant group sees the change being tested. Both groups should be as similar as possible apart from the change, which random assignment helps with. Comparing the control and variant metrics shows the effect of the change.

## 10: What is a hypothesis in an A/B test?

A hypothesis is a clear statement of the change, the expected effect and the reason behind it. For example, "Showing a shipping cost on the product page will raise checkout starts by 3 percent, because fewer users will leave at the cart step." Writing the hypothesis before the test keeps the team from picking a metric after seeing the results.

## 11: What is a primary metric and a guardrail metric?

The primary metric is the one the test is designed to move, such as purchase conversion rate. Guardrail metrics are measures that must not get worse, such as page load time, refund rate or error rate. A test can win on the primary metric and still be stopped if a guardrail drops.

## 12: What is an evaluation context in a feature flag SDK?

The evaluation context is the set of data about the current user or request that the flag rules use. It usually includes an identifier, plan, country, device type or app version. The SDK passes this context to the flag service or the local rule engine to decide the flag value.

## 13: What is the default value in a flag call and why does it matter?

The default value is what the SDK returns when it cannot get a real value, for example when the network is down, the flag does not exist or the SDK has not loaded yet. Choose the default carefully, because it is the behavior most users will see during an outage. For a new feature the default is usually off, and for a kill switch on a stable feature the default is usually on.

## 14: What is the difference between client-side and server-side flag evaluation?

Client-side evaluation runs in the browser or mobile app, which lets the UI change without a server round trip. Server-side evaluation runs on your backend, which keeps targeting rules and secret values hidden. Server-side is safer for access control, while client-side is simpler for UI-only experiments.

## 15: What is a targeting rule?

A targeting rule decides which users get which flag value based on their attributes. For example, a rule can say "enable for users where country is DE and plan is pro". Rules are checked in order, and the first matching rule usually decides the result.

## 16: What is a percentage rollout?

A percentage rollout enables a feature for a set share of users, such as 5 percent, then raises the share over time. The SDK or the flag service chooses users by a stable bucket, so the same user keeps the same result across requests. Percentage rollouts let teams watch errors and metrics while the audience grows.

## 17: What is sticky bucketing?

Sticky bucketing makes sure a user stays in the same experiment variant every time they come back. Without it, a user could see the control on one visit and the variant on the next, which corrupts the test. Sticky assignment is usually done with a deterministic hash of a stable ID, and sometimes with a stored cookie or database record.

## 18: What is a bucketing key?

A bucketing key is the value used to pick the bucket, such as a user ID, an anonymous visitor ID, a device ID or an account ID. The key decides who stays in the same variant. Choosing the wrong key, such as a random session ID for a logged-in test, can make results inconsistent.

## 19: How should you name feature flags?

Use a clear, lowercase name that says what the flag does, for example `new-checkout-flow` or `show-shipping-estimate`. Avoid names that only describe the team or ticket number, because the name stays in the code long after the ticket is closed. Many teams add a prefix, such as `exp-` for experiments or `ops-` for kill switches, so the type is visible.

## 20: What is a holdout group?

A holdout group is a set of users kept out of a set of changes or experiments for a longer time. It shows the long-term effect of all the changes combined compared with a group that sees everything. Holdouts are useful when many small tests run at once.

## 21: What is statistical significance in an A/B test?

A result is statistically significant when the difference between the control and variant is unlikely to come from random chance alone. Teams usually use a threshold such as a p-value below 0.05, which is a 5 percent significance level. Significance does not tell you whether the effect is large or useful, so the size of the effect also matters.

## 22: What is a p-value in plain words?

A p-value is the chance of seeing a difference at least as large as the one measured if there were really no difference between the variants. A small p-value, such as 0.02, means the result would be rare under the no-effect assumption. It is not the chance that the variant is better.

## 23: Why do you calculate sample size before an A/B test?

The sample size tells you how many users you need in each group to detect the smallest effect you care about, with a chosen level of confidence and power. Without it, teams stop tests too early, and small tests often show false winners. Inputs include the baseline rate, the minimum detectable effect and the significance level.

## 24: What is an A/A test?

An A/A test splits users into two groups that both get the same experience. It checks that the testing setup works, such as random assignment, metric tracking and the statistics calculations. If an A/A test shows a big significant difference, something in the setup is wrong.

## 25: What is a novelty effect?

A novelty effect happens when users react strongly to a change just because it is new. The early numbers can look good, then fade after a few weeks. Running a test long enough to get past the novelty period helps teams avoid shipping something that only looked good at the start.

## 26: What is OpenFeature?

OpenFeature is an open standard and set of SDKs for feature flags, hosted by the Cloud Native Computing Foundation. It gives application code one API for evaluating flags, and a provider plugin connects that API to a flag service such as LaunchDarkly, GrowthBook, Unleash or a simple JSON file. Switching vendors then means changing the provider, not every call site.

## 27: What is a provider in OpenFeature?

A provider is the plugin that does the real flag evaluation and talks to the backend. The application registers one provider with the OpenFeature API, and all clients use it. A provider can be a vendor SDK wrapper, an in-memory provider for tests, or a custom class that reads flags from your own store.

## 28: What is the difference between a flag service and a flag SDK?

A flag service is the hosted product or self-hosted server that stores flags, targeting rules and the admin dashboard. A flag SDK is the library in your app that asks the service for values and evaluates them. The SDK caches results, so the app keeps working if the service has a short outage.

## 29: How do you enable a flag only for internal users?

Add a targeting rule that matches a trusted attribute, such as an email domain or an internal group flag set by your login system. Check that the attribute comes from a verified source, not from user input. Internal-only rollouts are a common first step before a public release.

## 30: What is flag debt?

Flag debt is the extra complexity that builds up when old flags stay in the code. Each stale flag adds branches to test, makes code harder to read and can hide bugs in the paths nobody uses. Teams manage it by setting owners and removal dates for flags and cleaning up after each rollout.

## 31: What is flicker when using feature flags in the UI?

Flicker is when the page first shows one version, then swaps to another after the flag value loads. It happens when the flag is fetched in the browser after the first render. It hurts trust and can break layouts, so teams fix it by loading flags before render or by using server-side values.

## 32: How can a cookie keep a visitor in the same variant?

A cookie can store the variant a visitor got, so the same visitor stays in the same group on later visits. The server or edge reads the cookie before rendering and sets it on the first visit. Cookies work for anonymous visitors, and they should be paired with a user ID once the visitor logs in.

## 33: How would you write a simple on or off check in JavaScript?

The simplest check reads a flag value and picks a code path. Keep the check in one place so the flag is easy to find and remove later.

```js
const flags = { "new-checkout": false };

function renderCheckout(user) {
  if (flags["new-checkout"]) {
    return renderNewCheckout(user);
  }
  return renderOldCheckout(user);
}
```

## 34: What is a canary release?

A canary release sends a new version to a small slice of traffic first, such as one server or 1 percent of users. The team watches errors and performance, then expands the slice if things look healthy. Canary releases can be done with deploys alone, or with flags for faster control.

## 35: What is dark launching?

Dark launching runs new code in production without showing the result to users. For example, the app calls a new search service in the background, logs the results and compares them with the old service, but the user only sees the old results. It lets teams test performance and correctness under real traffic.

## 36: What is progressive delivery?

Progressive delivery is a way to release changes in small, controlled steps, such as canary, percentage rollouts and targeted groups. Each step has checks that stop the rollout if metrics get worse. Feature flags are one of the main tools for doing this.

## 37: What is the difference between a feature flag and a feature branch?

A feature branch is a Git concept that keeps unfinished work out of the main line until it is merged. A feature flag is a runtime switch that lets unfinished code live in the main branch and stay off for users. Many teams use flags to avoid long-lived feature branches, because long branches are hard to merge.

## 38: How are flag values usually stored?

Flags can live in a hosted SaaS dashboard, a self-hosted service, a JSON or YAML file in the repo, environment variables or a database table. Hosted services add targeting, audit logs and fast updates. Files and environment variables are simpler but need a deploy to change values.

## 39: What is a developer override?

A developer override lets a developer force a flag to a value on their own machine or browser, for testing. It is usually done with a local config file, a URL parameter or a browser storage key. Overrides must be disabled in production, or only allowed for signed-in staff, so users cannot use them.

## 40: What is a segment in a flag system?

A segment is a named group of users, such as beta testers, enterprise accounts or users in a region. You can reuse a segment in many flags instead of repeating the same rules. Segments can be static lists or built from attribute rules that update over time.

## 41: What is an exposure event?

An exposure event is a record that a specific user was shown a specific variant. Exposure events are the basis for experiment analysis, because they say who was in the test. Log exposure when the variant is actually shown to the user, not when the flag is only checked, so the data stays clean.

## 42: What is the difference between a user and a session as a unit of randomization?

A user unit gives the same variant on every visit, which is best for most product changes. A session unit reassigns on each session, which can be useful for short tests but makes long-term effects harder to measure. The unit should match the level where the change is seen and the metric is measured.

## 43: What is a variant in a multivariate test?

A variant is one of the options being tested, such as "A", "B" or "C". A multivariate test can have more than two variants, and each variant gets a share of traffic. The traffic shares must add up to 100 percent, and each variant needs enough users to measure a result.

## 44: What is a conversion event?

A conversion event is an action that counts as success for the test, such as a completed purchase, a form submit or a plan upgrade. The team defines it before the test starts. Clear event definitions prevent people from picking a different success event after the test ends.

## 45: What is the default state of a flag when the service is unreachable?

The default state is the value the SDK uses when it cannot reach the flag service and has no cached value. It should be the safe choice for users, usually the old behavior for new features. The team should decide the default during design, not during an outage.

## 46: How do you find out which variant a user saw?

Log an exposure event with the user ID, the experiment key and the variant name when the user sees the feature. Most flag SDKs have a hook or callback for this, or you can log it yourself at the call site. Without this record, you cannot link results to the test.

## 47: What does it mean to ramp up a flag?

Ramping up means increasing the share of users who get a new feature over time, such as 1 percent, 10 percent, 50 percent and then 100 percent. Teams wait between steps to check metrics and errors. A ramp can be paused or rolled back at any step.

## 48: What is a rollback in the context of flags?

A flag rollback sets the flag back to the old value, which stops the new behavior for users without a deploy. It is faster than a code rollback, especially when the old code has already been removed from the main branch. Flags do not undo data changes, so write migrations with that in mind.

## 49: What is the purpose of a flag key?

A flag key is the unique string that identifies a flag in code and in the flag service. Code uses it to ask for a value, so renaming a key breaks the call sites. Treat keys as stable IDs and add new flags instead of renaming old ones.

## 50: How should a flag differ between environments?

Teams often turn on a new flag in development first, then staging, then a small production slice, then all users. Each environment can have its own rules and values. Using the same flag key everywhere makes it easier to compare behavior across the steps.

# Moderate Questions (51-100)

## 51: How does hash-based bucketing work?

Hash-based bucketing turns a stable ID into a number, then maps that number to a bucket from 0 to 99. A user is in the rollout when their bucket is below the rollout percentage. The same ID always gives the same bucket, so no database lookup is needed.

```js
import { createHash } from "node:crypto";

export function bucketFor(flagKey, userId) {
  const digest = createHash("sha256").update(`${flagKey}:${userId}`).digest();
  return digest.readUInt32BE(0) % 100;
}

export function isInRollout(flagKey, userId, percent) {
  return bucketFor(flagKey, userId) < percent;
}
```

## 52: Why should the hash include the flag key?

Without the flag key in the hash, the same users land in the low buckets for every flag. A 5 percent rollout of one flag would then always go to the same 5 percent of users as a 5 percent test of another flag. Adding the flag key, or a per-experiment salt, makes each experiment split users independently.

## 53: What is a sample ratio mismatch?

A sample ratio mismatch (SRM) happens when the actual split of users does not match the planned split, such as 50/50 planned but 52/48 observed. SRM usually points to a bug in assignment, logging or bot filtering, not to a real effect. Results from an SRM test are not trustworthy until the cause is fixed.

## 54: How do you check for a sample ratio mismatch?

Run a chi-square goodness-of-fit test on the observed counts against the planned split. A very small p-value, often below 0.001 in many teams, is a warning sign. Many experiment platforms run this check automatically and flag the test.

```js
// Two groups, planned 50/50. Chi-square with 1 degree of freedom.
export function srmChiSquare(countA, countB) {
  const total = countA + countB;
  const expected = total / 2;
  return (
    (countA - expected) ** 2 / expected + (countB - expected) ** 2 / expected
  );
}

// A chi-square value above 10.83 is p < 0.001 with 1 degree of freedom.
console.log(srmChiSquare(50000, 50900) > 10.83 ? "SRM likely" : "OK");
```

## 55: What is a fixed-horizon test?

A fixed-horizon test picks a sample size or end date before it starts and analyzes the data only when it ends. The error rate stays under control because the team looks at the results once. It is the default approach behind the basic significance tests.

## 56: Why is peeking at results and stopping early a problem?

Each time you check a test and stop when it looks significant, the chance of a false win goes up. With frequent checks, a test with no real effect can cross the significance line by chance. Teams either agree on a fixed end date or use a sequential method that adjusts for repeated checks.

## 57: What is sequential testing?

Sequential testing is a set of methods that allow checks during the test while still controlling the false positive rate. Examples include group sequential designs and always-valid p-values. They let teams stop early for a clear win or harm, at the cost of needing more users to show a small effect.

## 58: What is a minimum detectable effect?

The minimum detectable effect (MDE) is the smallest change in the metric that the test is designed to detect. A smaller MDE needs more users. Teams pick the MDE based on business value, because an effect smaller than that is not worth the cost of the change.

## 59: What is a multi-armed bandit, and how does it differ from an A/B test?

A multi-armed bandit changes traffic allocation during the test, sending more users to the variant that looks better. It reduces the cost of showing a losing variant, but it is harder to get a clean effect estimate. An A/B test keeps a fixed split, which suits questions where the team needs a precise answer.

## 60: What are the security trade-offs of client-side flag evaluation?

Client-side SDKs send the flag values, and often the full rule set, to the browser. Anyone can read them in DevTools. Never use a client flag to protect paid content, admin pages or data access. The server must always check permissions on its own.

## 61: How do you bootstrap a client-side SDK with server values?

Bootstrapping means the server sends the flag values in the HTML, so the client SDK starts with real values and does not need a network call before the first render. Many client SDKs, including GrowthBook and LaunchDarkly, support passing initial values so the first render has real data. This avoids flicker and keeps the server and client on the same value.

```js
// Server side (Express): put the values in the page as JSON.
app.get("/", (req, res) => {
  const flags = { "new-checkout": isInRollout("new-checkout", req.userId, 50) };
  res.send(`<script>window.__FLAGS__ = ${JSON.stringify(flags)};</script>`);
});
```

The client reads `window.__FLAGS__` before the app renders. In a real app, escape the JSON so user data cannot break out of the script tag.

## 62: How do you avoid flicker in a React app?

Load the flag values before the first render, either from the server, a cookie or a build-time value. Then the component reads the value synchronously and renders the right version once. If the value must come from the network, show a neutral placeholder or wait for the SDK to be ready, instead of rendering the default and swapping later.

## 63: What is the OpenFeature client and API split?

OpenFeature has one global API object that holds the provider and the global context. Your code gets a named client from it with `OpenFeature.getClient()`, and the client makes the evaluation calls. Clients can carry their own domain name and context, which helps when different parts of an app use different providers.

## 64: How do you set context in OpenFeature for the web?

Set the global context with `OpenFeature.setContext()` once the user is known, and pass a `targetingKey` to identify the user. Use `setProviderAndWait()` so the first evaluation does not return defaults. The sample below shows a basic setup for a single-page app.

```js
import { OpenFeature } from "@openfeature/web-sdk";
import { MyVendorProvider } from "./my-vendor-provider.js";

await OpenFeature.setProviderAndWait(
  new MyVendorProvider({ clientKey: "public-key" }),
);

OpenFeature.setContext({
  targetingKey: currentUser.id,
  plan: currentUser.plan,
  country: currentUser.country,
});

const client = OpenFeature.getClient();
const showNewCheckout = client.getBooleanValue("new-checkout", false);
```

`MyVendorProvider` is a placeholder for a real provider from your vendor or your own class.

## 65: What is the difference between getBooleanValue and getBooleanDetails in OpenFeature?

`getBooleanValue()` returns only the value, which is what most code needs. `getBooleanDetails()` also returns the reason, the variant, the flag metadata and any error code. Use details when you log why a flag had its value, such as a default used because the provider was not ready.

## 66: How do you use OpenFeature hooks?

Hooks run around each flag evaluation. The common stages are before, after, error and finally, and they receive the flag key, the context and the result. Hooks are the right place for exposure logging, metrics on flag errors or extra validation of the context. Keep hooks fast, because they run on every evaluation.

## 67: How do you use OpenFeature in React?

Wrap the app in `OpenFeatureProvider` from `@openfeature/react-sdk` and read flags with hooks such as `useBooleanFlagValue`. The hook re-renders the component when the flag changes. Import everything from `@openfeature/react-sdk`, not from the web SDK directly.

```jsx
import {
  OpenFeatureProvider,
  useBooleanFlagValue,
} from "@openfeature/react-sdk";

export function App() {
  return (
    <OpenFeatureProvider>
      <Checkout />
    </OpenFeatureProvider>
  );
}

function Checkout() {
  const showNewCheckout = useBooleanFlagValue("new-checkout", false);
  return showNewCheckout ? <NewCheckout /> : <OldCheckout />;
}
```

`NewCheckout` and `OldCheckout` are placeholder components. Set the provider and context before the first render.

## 68: How do you read a flag in the LaunchDarkly JavaScript SDK?

Create a client with a client-side ID and a context, start it, wait for it to initialize, then call `variation()` with a default. The wait call takes a timeout so a slow network does not hang the page. The sample uses the v4 API of `@launchdarkly/js-client-sdk`.

```js
import * as LDClient from "@launchdarkly/js-client-sdk";

const client = LDClient.createClient(
  "your-client-side-id",
  { kind: "user", key: currentUser.id, plan: currentUser.plan },
  { streaming: true },
);

await client.start();
await client.waitForInitialization({ timeout: 5 });

const showNewCheckout = client.variation("new-checkout", false);
```

The `timeout` is in seconds. If the wait times out, `variation()` returns the default value.

## 69: How do you react to flag changes in the LaunchDarkly client?

Subscribe to a flag change event with `client.on('change:<flag-key>', handler)`. The handler receives the new value, so the UI can update when a flag changes without a page reload. Remove the listener when the component unmounts, to avoid leaks.

## 70: What is the difference between GrowthBook isOn and getFeatureValue?

`isOn()` returns a boolean for on or off features, and `getFeatureValue(key, fallback)` returns the value of the feature, which can be a string, number or JSON. The fallback is used when the feature is missing or not yet loaded. Use `isOn()` for simple switches and `getFeatureValue()` when the feature carries a value.

## 71: How do you set up GrowthBook in the browser?

Create a `GrowthBook` instance with the API host, the client key and the user attributes, then call `init()`. Set a tracking callback so experiment exposures reach your analytics. The example uses the `@growthbook/growthbook` package.

```js
import { GrowthBook } from "@growthbook/growthbook";

const gb = new GrowthBook({
  apiHost: "https://cdn.growthbook.io",
  clientKey: "sdk-client-key",
  attributes: { id: currentUser.id, plan: currentUser.plan },
  trackingCallback: (experiment, result) => {
    analytics.track("Experiment Viewed", {
      experimentId: experiment.key,
      variationKey: result.key,
    });
  },
});

await gb.init();

const showNewCheckout = gb.isOn("new-checkout");
```

`analytics` is a placeholder for your own tracking client. Check the GrowthBook docs for the exact fields in the result object for your SDK version.

## 72: How do you set up Unleash with the proxy client in the browser?

Create an `UnleashClient` with the proxy URL, the client key, an app name and the user context. Start it, and wait for the `ready` event before you read flags, since values before that can be wrong. The `unleash-proxy-client` package is the browser client for the Unleash proxy.

```js
import { UnleashClient } from "unleash-proxy-client";

const unleash = new UnleashClient({
  url: "https://proxy.example.com/proxy",
  clientKey: "proxy-client-key",
  appName: "web-app",
  context: { userId: currentUser.id, plan: currentUser.plan },
});

unleash.on("ready", () => {
  const showNewCheckout = unleash.isEnabled("new-checkout");
  console.log(showNewCheckout);
});

unleash.start();
```

## 73: What is the difference between isEnabled and getVariant in Unleash?

`isEnabled()` answers whether a feature is on for the current context. `getVariant()` returns a variant object with a name, a payload and an enabled flag, which is used for multivariate tests. If the feature is off or has no variants, `getVariant()` returns a disabled variant instead of `undefined`.

## 74: How do you update the context in Unleash after login?

Call `updateContext()` with the new context, such as the user ID after sign-in. The client then uses the new context for rules and fetches fresh flag data from the proxy. This keeps anonymous and logged-in behavior consistent without reloading the page.

## 75: How do you evaluate flags in an Express server?

Build a request-scoped context from the authenticated user, then evaluate each flag with that context. Do not keep one global context for all requests, because that mixes up users. A small middleware can attach the flag helper to the request object.

```js
import express from "express";
import { isInRollout } from "./bucket.js";

const app = express();

app.use((req, res, next) => {
  req.flag = (key, percent) =>
    isInRollout(key, req.user?.id ?? req.ip, percent);
  next();
});

app.get("/checkout", (req, res) => {
  if (req.flag("new-checkout", 25)) {
    return res.send("new checkout");
  }
  res.send("old checkout");
});
```

Using `req.ip` for anonymous users is a fallback, since many users can share one IP address.

## 76: How do you evaluate flags in an edge function with cookies?

Read the variant from a cookie, or assign one on the first visit and set the cookie in the response. The edge runs before the page is cached or rendered, so the right variant is picked without flicker. Add a `Vary` header on the cookie, or cache each variant under its own key, so the CDN does not serve one variant to everyone.

## 77: How do you do an A/B test on server-rendered pages without flicker?

Assign the variant in middleware before the page renders, store it in a cookie and render the matching HTML on the server. The browser never sees the other version, so no swap happens. Make sure any page cache keys include the variant, or the cache will mix the versions.

## 78: How do you clean up stale flags in a codebase?

Start with a list of flags that are fully rolled out or have not changed for a set time. Search the code for each key, remove the dead branch and delete the flag from the service after the code is merged. Many teams add a lint rule or a CI check that fails when a flag has passed its expiry date.

## 79: How do you find flags that are no longer used in code?

Extract every flag key used in code with a search, then compare that list with the keys in the flag service. Keys that exist in the service but not in the code are candidates for deletion. Flag SDKs and vendor tools can also report when a flag was last evaluated.

## 80: What problems come from nested flags?

Nested flags, where one flag check sits inside another, make the number of code paths grow fast. Two flags with two values each give four paths to test, and that multiplies. Keep flags flat where possible, and remove the inner flag as soon as the outer one is finished.

## 81: How do you test code behind a flag?

Test each branch by overriding the flag to each value in the test setup. Most providers let you pass a static value or an in-memory provider that returns fixed results. Make sure the tests run both paths, not only the path that is on in production.

```js
import { describe, it, expect } from "vitest";
import { renderCheckout } from "./checkout.js";

describe("checkout with the new flow", () => {
  it("renders the new checkout when the flag is on", () => {
    const html = renderCheckout({ flags: { "new-checkout": true } });
    expect(html).toContain("new-checkout");
  });
});
```

## 82: How do you keep flag checks out of business logic?

Put flag checks at the edges, such as the route handler, the component or the service entry point, and keep the core logic free of them. Pass the chosen behavior down as a plain function or option. This makes the logic easy to test and the flag easy to remove.

## 83: Does a client-side flag replace server authorization?

No. A client-side flag only changes what the UI shows, and anyone can call the API directly. The server must check permissions for any protected action, even if the flag is on. Flags control rollout, while authorization controls access.

## 84: What is a prerequisite flag?

A prerequisite flag is a flag that must be on before another flag can be evaluated. For example, a "new-billing-ui" flag can require the "billing-v2-api" flag to be on first. Prerequisites help model dependencies between features without writing extra checks in code.

## 85: How do you roll out a flag to users in one region only?

Use an attribute such as country or region in the context, and add a targeting rule that matches it. Make sure the region comes from a trusted source, such as the billing address or the server geo lookup, not from a user-set field. Combine it with a percentage rollout if you want to start small inside that region.

## 86: How do you keep a percentage rollout consistent across devices?

Bucket by a stable user ID instead of a device or cookie ID. A user with a phone and a laptop then gets the same result on both. Anonymous users need a stored ID, and the ID should be merged into the user ID at login so the bucket does not change.

## 87: What is a mutually exclusive experiment group?

A mutually exclusive group, also called a layer or a namespace, is a set of experiments that cannot share users. Each user is assigned to one experiment in the group, which avoids overlap between tests on the same page. It is used when two tests would change the same part of the product.

## 88: How do you handle a test that spans several pages?

Assign the variant once at the start of the user journey, then store it in a cookie or in the user profile. Every page reads the same assignment, so the user sees a consistent experience. Without this, the user can switch variants between pages and the metric becomes hard to read.

## 89: What is a guardrail alert?

A guardrail alert is an automatic warning when a guardrail metric crosses a set threshold during a test or rollout. It helps teams stop harm quickly, such as a spike in errors after a ramp. Set the threshold from normal variation in the data, not from a guess.

## 90: What is the difference between a one-sided and a two-sided test?

A two-sided test checks for a change in either direction, up or down. A one-sided test checks for a change in one direction only, such as an increase. Two-sided tests are the safer default, because a feature can hurt a metric as easily as it helps it.

## 91: What is the multiple comparisons problem?

When a test looks at many metrics or many variants, the chance that at least one shows a false positive goes up. Checking 20 metrics at a 5 percent level will often find one "significant" result by chance. Teams limit this by naming one primary metric, correcting for multiple tests or treating extra metrics as exploratory.

## 92: What is the Bonferroni correction?

The Bonferroni correction divides the significance level by the number of tests. With 5 metrics and a 0.05 level, each test must reach p less than 0.01. It is simple and strict, so it can miss real effects when there are many tests.

## 93: How do you roll back a flag safely?

Turn the flag off, which should be a quick single action that does not need a deploy. Then check that the users who saw the variant are back on the old path, and that any data they wrote in the new path still works. Document the rollback reason so the next attempt can learn from it.

## 94: How do you handle a flag that changes during a user's session?

Decide on the rule before the test. Some teams keep the first assignment for the whole session, and others update the value when the flag changes. If the change affects the page the user is on, a reload or a clear message may be needed to avoid mixed states.

## 95: How do you keep flags typed in TypeScript?

Define the flag keys and their value types in one place, then build a small wrapper that only accepts those keys. The compiler catches typos and wrong types. This also gives you a single list to review when cleaning up stale flags.

```ts
type FlagValues = {
  "new-checkout": boolean;
  "checkout-layout": "a" | "b" | "c";
};

type FlagKey = keyof FlagValues;

export function getFlag<K extends FlagKey>(
  key: K,
  fallback: FlagValues[K],
): FlagValues[K] {
  // Call your provider here, for example client.getBooleanValue for boolean keys.
  return fallback;
}

const layout = getFlag("checkout-layout", "a");
```

## 96: How do you handle a flag service that is slow to respond?

Set a short timeout on the initial fetch, and use the default value if the timeout passes. Cache the last known values in memory or in local storage, so the next page load can use them. The app should work with the defaults, not wait for the network.

## 97: What is the unit of randomization and why does it matter?

The unit of randomization is what gets assigned to a variant, such as a user, account, device or session. The unit should match where the change is seen and where the metric is measured. If the metric is per account but users are randomized, a single account with many users can mix groups.

## 98: What is interference between experiments?

Interference happens when two experiments change the same thing, so the effect of one depends on the other. Both tests then show results that are hard to explain. Mutually exclusive groups or careful planning reduce interference.

## 99: How do you handle identity changes in experiments, such as logged-out to logged-in?

Alias the anonymous ID to the user ID at login, so the assignment carries over. Without aliasing, a user can move to another variant after login and show mixed results. Log both IDs so the analysis can join the records.

## 100: What are the trade-offs of building a flag system in-house versus buying one?

Building gives you full control and no per-seat cost, but you must handle SDKs, streaming, audit logs, targeting UI and uptime. Buying gets you those features quickly, but it adds cost and a vendor dependency. Many teams start with OpenFeature and a simple provider, so switching later is easier.

# Advanced Questions (101-150)

## 101: How does a flag engine decide the value for a request?

A typical engine checks the flag's prerequisites first, then walks the targeting rules in order, and uses the first rule that matches. If no rule matches, it applies the percentage rollout or the default. The result should be deterministic for the same context and flag version, so every service agrees on the answer.

## 102: How do SDKs get flag updates?

SDKs either stream changes over a long-lived connection, usually server-sent events, or poll the service at an interval. Streaming gives fast updates with fewer requests, but it needs a fallback when the connection drops. Polling is simpler and easier to put behind a CDN, but changes take longer to show.

## 103: How does a streaming SDK recover from a dropped connection?

The SDK reconnects with backoff, and it keeps serving the last known values while it is disconnected. When the connection comes back, it refreshes the values, so changes that happened during the gap are applied. Good SDKs also fall back to polling if streaming keeps failing.

## 104: What is the difference between remote and local flag evaluation?

Remote evaluation sends each decision to the flag service over the network. Local evaluation downloads the flag rules and runs them inside your process or on the edge. Local evaluation is faster and works offline from the service, but it needs a way to keep the rules fresh and safe to ship.

## 105: How do you ship flag rules to the edge safely?

Publish a compact JSON version of the rules, often signed or encrypted, and load it into the edge runtime at deploy or on a short refresh cycle. The edge uses the same hash and bucket logic as the server, so results match. Keep the payload small, because edge runtimes have memory and time limits.

## 106: How do you make a flag system highly available?

Put a cache in the SDK, keep the last known good values on disk or in memory, and avoid blocking the request on the network. The flag service should run in multiple regions behind a CDN for reads. Monitor SDK staleness and fallback rates, not only the service uptime.

## 107: How do you validate flag definitions before they go live?

Store flags as JSON or YAML in a repo, validate them with a schema in CI, and run a dry run with sample contexts to see the output. Check for unknown keys, bad percentages that do not add up to 100 for variants, and rules that never match. The same validation should run on the service's publish step.

## 108: How do you write a server-side flag client with a cache in Node.js?

Keep a short-lived cache of flag values in memory and refresh it in the background. Serve stale values while a refresh runs, so requests are not slowed by the network. The sample uses a simple time-to-live check and a fallback value.

```js
export function createFlagCache(fetchFlags, ttlMs = 30_000) {
  let cache = { value: null, loadedAt: 0 };
  let refresh = null;

  async function load() {
    if (!refresh) {
      refresh = fetchFlags()
        .then((value) => {
          cache = { value, loadedAt: Date.now() };
        })
        .catch(() => {
          // Keep the last good value when the fetch fails.
        })
        .finally(() => {
          refresh = null;
        });
    }
    return refresh;
  }

  return {
    async get(key, fallback) {
      if (!cache.value || Date.now() - cache.loadedAt > ttlMs) {
        load();
      }
      return cache.value?.[key] ?? fallback;
    },
  };
}
```

The first call can still return the fallback when the cache is empty, so warm the cache at startup.

## 109: What is CUPED?

CUPED (Controlled-experiment Using Pre-Experiment Data) reduces variance in an experiment by using a metric measured before the test. For each user, it subtracts the part of the metric that the pre-period value explains. Lower variance means the same effect can be detected with fewer users.

The adjusted value is `Y - theta * (X - mean(X))`, where `X` is the pre-period value and `theta` is `cov(Y, X) / var(X)`. The adjustment does not change the expected difference between groups, only its noise.

## 110: How do you compute a z-test for two conversion rates?

Compute the pooled conversion rate, the standard error from the pooled rate, and the z-score from the difference in rates. A z-score above about 1.96 in absolute value gives a two-sided p-value below 0.05. The example below uses plain JavaScript.

```js
export function twoProportionZTest(conversionsA, usersA, conversionsB, usersB) {
  const pA = conversionsA / usersA;
  const pB = conversionsB / usersB;
  const pooled = (conversionsA + conversionsB) / (usersA + usersB);
  const se = Math.sqrt(pooled * (1 - pooled) * (1 / usersA + 1 / usersB));
  const z = (pB - pA) / se;
  return { diff: pB - pA, z };
}
```

Use the result with a normal distribution table or a stats library to get the p-value. The test assumes large enough samples.

## 111: How do you compute a confidence interval for the difference in means?

Take the difference between the two means, then add and subtract the critical value times the standard error of the difference. The standard error comes from each group's variance divided by its size, summed across groups. A 95 percent interval uses a critical value of about 1.96 for large samples.

```js
export function diffInMeansCI(meanA, varA, nA, meanB, varB, nB) {
  const diff = meanB - meanA;
  const se = Math.sqrt(varA / nA + varB / nB);
  return { diff, low: diff - 1.96 * se, high: diff + 1.96 * se };
}
```

An interval that includes zero means the data does not rule out no effect.

## 112: What is Bayesian A/B testing?

Bayesian A/B testing models each variant's rate as a probability distribution, then reports the chance that the variant is better and the expected loss from choosing it. It answers questions that business teams often ask directly. It still needs a prior, and the results can be sensitive to it, so teams document the prior before the test.

## 113: What is the false discovery rate?

The false discovery rate (FDR) is the share of significant results that are false positives. When a company runs hundreds of tests a year, a 5 percent significance level alone can give many false wins. Methods such as the Benjamini-Hochberg procedure control the FDR across a batch of tests.

## 114: What are the pitfalls of segment analysis?

Looking at many segments after the test often finds a segment with a big effect by chance. Segment effects should be planned in advance, or treated as hypotheses for a follow-up test. Also check that the segment was not defined by the treatment itself, such as users who clicked the new button.

## 115: What is Simpson's paradox in experiments?

Simpson's paradox happens when the overall result points one way, but every segment points the other way, or the reverse. It often comes from unequal group mixes across segments, such as more mobile users in one group. Checking the randomization balance and the segment mix helps catch it.

## 116: How do you run experiments on ranking or recommendation systems?

Interleaving mixes results from two rankers into one list and records which ranker each click came from. It needs fewer users than a full A/B test for ranking changes. A standard A/B test still matters for business metrics, because interleaving only measures user preference for the list.

## 117: Why does the delta method matter for ratio metrics?

A ratio metric, such as revenue per session, has a numerator and a denominator that vary per user. Treating the ratio as a simple mean gives the wrong variance. The delta method gives a correct standard error for ratios, and many experiment platforms use it by default.

## 118: How do you handle skewed metrics such as revenue?

Revenue is often heavy-tailed, so a few big buyers can flip the result. Teams use winsorizing, which caps extreme values at a percentile, or use the bootstrap to get a better interval. They also report the metric for trimmed or capped users and check whether the result holds.

## 119: How do you analyze experiments with network effects?

In marketplaces or social apps, users influence each other, so a user-level split can leak effects across groups. Cluster randomization, such as splitting by city or friend group, reduces the leak. Analysis then uses cluster-level data, and the sample size is much larger than the user count suggests.

## 120: What is switchback testing?

A switchback test changes the treatment over time for a whole area, such as switching a delivery rule on and off every hour in a city. It suits systems where users share resources, like drivers or inventory. Analysis compares time blocks, and carryover between blocks has to be considered.

## 121: How can a global flag client leak data between requests in SSR?

If a server keeps one flag client with the context set once, a request can read another user's flags when requests overlap. The fix is to create the context per request, or to pass it into each call, so that no user data is stored globally. Frameworks that run async code per request can use async context to keep it isolated.

## 122: How does an OpenFeature provider work internally?

A provider implements methods such as resolving boolean, string, number and object values, and each one returns a value, a variant and a reason. The OpenFeature SDK calls the provider with the flag key, the default and the merged context. Providers can also expose events for configuration changes and handle errors by returning the default with an error code.

## 123: How does OpenFeature merge evaluation context?

Context comes from several levels: the global API context, the client context, the invocation context on each call, and sometimes a transaction context for the current request. Values from more specific levels override less specific ones. This lets you set user data once and add per-call details without repeating them.

## 124: How do you handle multi-tenant flags with per-tenant overrides?

Store a default value for each flag, then per-tenant overrides with the tenant ID in the rules. Evaluate with the tenant in the context, and cache results per tenant so one tenant's override does not leak to others. Limit who can change overrides, and log every change.

## 125: How do you keep experiment assignment the same on the server and the client?

Use the same bucketing algorithm, the same hash function and the same salt in both places. Test this with shared golden test vectors, which are known inputs with expected buckets. Any change to the hash breaks every running experiment, so treat it as a breaking change.

## 126: How do you keep client-side flag payloads small?

Send only the flags the page needs, not the full rule set. Strip rules that are not used on the client, and compress the JSON. Load flags per route when possible, so each page downloads a small set.

## 127: How do you roll back a rollout automatically when metrics drop?

Set guardrail thresholds, watch them during the ramp, and trigger a rollback when a metric crosses the limit for a set time. The action sets the flag to off through the API, and it sends an alert to the owner. Automatic rollback needs careful thresholds, or noise will cause false stops.

## 128: How do flags help with database schema changes?

Use the expand and contract pattern: add the new column, write to both old and new, switch reads behind a flag, then remove the old path. The flag lets you move reads back quickly if the new path fails. Remove the flag and the old column only after the data is fully migrated.

## 129: How do you secure a flag management system?

Use single sign-on, role-based access so only certain people can change production flags, and approval steps for risky changes. Keep an audit log of who changed what and when. Use separate API keys for server and client SDKs, and treat server keys as secrets.

## 130: How do you avoid personal data in flag contexts and analytics?

Send only the attributes the rules need, and use stable opaque IDs instead of emails or names. Hash or drop sensitive fields before they leave the server, and check the vendor's data policy. Also limit what the analytics events include, since exposure events often carry the user ID.

## 131: How do ad blockers and privacy tools affect client-side experiments?

Some blockers stop the SDK from loading or block analytics calls, so the user may get the default value without any error. The sample of users in each group can also be skewed if one variant loads more slowly. Server-side assignment or a fallback path reduces this effect.

## 132: How do you cache a personalized page at the CDN with flags?

Cache one copy per variant, using the variant as part of the cache key, or send a `Vary` header for the cookie that holds it. Do not cache a page that depends on a user-specific flag under a shared key. Test the cache with the different variants, because a single wrong key can serve one user's version to everyone.

## 133: How do you test that bucketing is fair?

Run the bucketing function on a large set of random IDs and check that each bucket gets close to its share, within the expected random error. Also check that the same ID always gets the same bucket, and that changing the flag key moves users to new buckets. These are property-based tests that run in CI.

## 134: How do you pass flag context across microservices?

Send the evaluation context in request headers or in trace baggage, and each service reads the values it needs. Avoid relying on each service to look up the user on its own, since that causes different answers. Keep the context small and signed when a service makes access decisions.

## 135: How do you detect flag drift between environments?

Compare the flag definitions in each environment on a schedule, such as the same keys, rules and default values. Differences that are not intended, such as a flag on in staging but missing in production, should raise an alert. Keep definitions in code or in a single source of truth when possible.

## 136: What does an experiment assignment service need?

It must return the same assignment for the same unit every time, record each exposure once and handle high traffic with low latency. It also needs a clear list of running experiments, a way to stop them and data quality checks. Most teams store assignments and exposures in an event stream for analysis.

## 137: Why does exposure logging need deduplication?

A user can trigger the same flag check many times in one page or session, and logging each check inflates the counts. Deduplicate by user, experiment and variant within a time window, or log once per page view. Clean exposure data is needed for correct sample sizes and metrics.

## 138: How do you handle a targeting change during a running experiment?

Changing who is eligible mid-test changes the population, which can bias the result. Either freeze the targeting for the test, or log the change and analyze the eligible population from the start. Users who already got a variant should keep it, if the test design says so.

## 139: How do you change traffic allocation during a running experiment?

Increase the variant's share by moving bucket ranges, and never change the salt or the hash, because that reshuffles all users. Users already in a group should stay in it when the design allows. Record the change time so the analysis can split the data before and after it.

## 140: What is the difference between sticky assignment in storage and a deterministic hash?

A deterministic hash computes the same bucket from the ID alone, so it needs no storage and works across devices with the same ID. Stored assignment keeps the decision even if the rules change, but it needs a database or a cookie. Many systems use a hash for the first assignment and store it to survive rule changes.

## 141: A flag rollout dropped checkout conversion by 5 percent, but the metric takes two days to update. What do you do?

Pause the ramp as soon as the early signal from error rates, latency or a faster proxy metric looks bad, and do not wait for the slow business metric. Roll the flag back to the old path for the affected users, then investigate with logs and exposure data. Once the cause is fixed, restart the ramp at a small percentage and watch the metrics again.

## 142: The flag service is down during a traffic spike. What is your fallback plan?

The SDKs should keep serving the last known values from cache, and if no cache exists, they use the defaults. Defaults should match the safe behavior for each flag, such as the stable checkout for a new feature. After the incident, review which flags had the wrong defaults and make sure the service is not a single point of failure.

## 143: You inherit 300 stale flags. How do you clean them up safely?

Group the flags by status, such as fully on for months, fully off, or unused in code. Start with the ones that are clearly dead, remove them in small pull requests, and rely on tests and staged rollouts to catch mistakes. Set owners and expiry dates for the rest, and add a CI check so new stale flags do not pile up again.

## 144: Two experiments both change the checkout button. How do you handle it?

Put both experiments in the same mutually exclusive group so each user is in one of them. If the team needs both at once, run a factorial design and analyze the interaction. Either way, agree on the owner and the order before the tests start.

## 145: A product manager wants to call a test a winner on day three because the result is significant. What do you say?

Explain that a test checked early and stopped when it looks good has a higher false positive rate. Ask whether the end date and sample size were set before the test, and whether the result passes the SRM check and the guardrails. If the team needs early decisions, use a sequential method designed for early stops.

## 146: The app flickers after hydration in a single-page app. How do you fix it?

The server and the client are probably using different flag values, or the client fetches the flag after the first render. Pass the server-side values into the page, use the same values in the client on hydration, and do not render the default before the real value is known. Check that the hash and context are the same on both sides.

## 147: The same user sees different flag values on phone and laptop. What is the likely cause?

The bucketing key is probably a device or cookie ID instead of a stable user ID, or the context differs between the two clients. Check which attributes each client sends, and confirm the user ID is set after login. Moving the bucket to the user ID or to an account ID keeps results the same across devices.

## 148: How do you handle flags in a service worker or an offline progressive web app?

Store the last known flag values in the cache or IndexedDB, and use them when the network is not available. The service worker should not depend on a live fetch to the flag service during install or fetch events. Add an expiry to the stored values so the app does not run on very old settings forever.

## 149: How do you measure and reduce the cost of flags?

Measure the bundle size of the SDK, the payload size of flag data, the latency of each evaluation and the number of flag calls per page. Remove unused flags, lazy-load the SDK for pages that do not need it, and avoid calling the same flag many times in a render. Keep the flag checks cheap, since they run on hot paths.

## 150: How would you design a feature flag system for a team of 50 engineers?

Start with OpenFeature in the app so the vendor can change later, and pick a service that gives targeting, streaming SDKs, audit logs and SSO. Set standards for flag naming, owners, expiry dates and cleanup, and enforce them with CI checks. Add exposure logging and an experiment analysis pipeline, and run a regular review of stale flags.
