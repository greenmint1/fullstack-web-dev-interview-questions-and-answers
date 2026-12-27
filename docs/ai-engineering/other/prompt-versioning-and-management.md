# Prompt Versioning and Management Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about prompt versioning and management, split into three levels: 50 easy, 50 moderate and 50 advanced. The questions cover storing prompts in git, templates, prompt registries with labels, rollout and rollback, A/B tests, and eval gates in CI. Code examples use JavaScript and Node.js. Tool notes reflect the public docs for Langfuse, LangSmith, PromptLayer and promptfoo as checked in late 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is prompt versioning?](#1-what-is-prompt-versioning)
- [2: Why should prompts be treated like code?](#2-why-should-prompts-be-treated-like-code)
- [3: What is prompt management?](#3-what-is-prompt-management)
- [4: What problems come from keeping prompts as plain strings in the source code?](#4-what-problems-come-from-keeping-prompts-as-plain-strings-in-the-source-code)
- [5: What is a prompt template?](#5-what-is-a-prompt-template)
- [6: What is a variable in a prompt template?](#6-what-is-a-variable-in-a-prompt-template)
- [7: What is the difference between a prompt and a prompt template?](#7-what-is-the-difference-between-a-prompt-and-a-prompt-template)
- [8: What is a prompt registry?](#8-what-is-a-prompt-registry)
- [9: Where can you store prompts?](#9-where-can-you-store-prompts)
- [10: What are the common ways to identify a prompt version?](#10-what-are-the-common-ways-to-identify-a-prompt-version)
- [11: What is a content hash for a prompt and how do you compute one in Node.js?](#11-what-is-a-content-hash-for-a-prompt-and-how-do-you-compute-one-in-nodejs)
- [12: What is a label on a prompt version?](#12-what-is-a-label-on-a-prompt-version)
- [13: What is the difference between the production label and the latest version?](#13-what-is-the-difference-between-the-production-label-and-the-latest-version)
- [14: What is a prompt changelog?](#14-what-is-a-prompt-changelog)
- [15: Why should each LLM call log the prompt version it used?](#15-why-should-each-llm-call-log-the-prompt-version-it-used)
- [16: What is a prompt diff and why do reviewers look at it?](#16-what-is-a-prompt-diff-and-why-do-reviewers-look-at-it)
- [17: How do you organize prompts as files in a Node.js repository?](#17-how-do-you-organize-prompts-as-files-in-a-nodejs-repository)
- [18: How do you load a prompt file and fill in its variables in Node.js?](#18-how-do-you-load-a-prompt-file-and-fill-in-its-variables-in-nodejs)
- [19: What is the difference between a system prompt and a user prompt in a stored template?](#19-what-is-the-difference-between-a-system-prompt-and-a-user-prompt-in-a-stored-template)
- [20: What is a rollback in prompt management?](#20-what-is-a-rollback-in-prompt-management)
- [21: What is a fallback prompt?](#21-what-is-a-fallback-prompt)
- [22: What is an eval in the context of prompt management?](#22-what-is-an-eval-in-the-context-of-prompt-management)
- [23: What is a golden dataset?](#23-what-is-a-golden-dataset)
- [24: What is prompt drift?](#24-what-is-prompt-drift)
- [25: What is the difference between a prompt version and a model version?](#25-what-is-the-difference-between-a-prompt-version-and-a-model-version)
- [26: Why should prompt changes go through a pull request?](#26-why-should-prompt-changes-go-through-a-pull-request)
- [27: What metadata should each prompt version have?](#27-what-metadata-should-each-prompt-version-have)
- [28: What is an immutable prompt version?](#28-what-is-an-immutable-prompt-version)
- [29: What does pinning a prompt version mean?](#29-what-does-pinning-a-prompt-version-mean)
- [30: What does promoting a prompt version mean?](#30-what-does-promoting-a-prompt-version-mean)
- [31: What are environments in prompt management?](#31-what-are-environments-in-prompt-management)
- [32: What can go wrong when a prompt change is not tested?](#32-what-can-go-wrong-when-a-prompt-change-is-not-tested)
- [33: What is a prompt lint check?](#33-what-is-a-prompt-lint-check)
- [34: How do you find missing variables in a prompt template in Node.js?](#34-how-do-you-find-missing-variables-in-a-prompt-template-in-nodejs)
- [35: What is the difference between a prompt name and a prompt ID?](#35-what-is-the-difference-between-a-prompt-name-and-a-prompt-id)
- [36: What is a prompt owner?](#36-what-is-a-prompt-owner)
- [37: What is a prompt test case?](#37-what-is-a-prompt-test-case)
- [38: What is a shared prompt partial?](#38-what-is-a-shared-prompt-partial)
- [39: What is the difference between a label and a version number?](#39-what-is-the-difference-between-a-label-and-a-version-number)
- [40: What does "prompt as configuration" mean?](#40-what-does-prompt-as-configuration-mean)
- [41: Why should a published prompt version not be edited in place?](#41-why-should-a-published-prompt-version-not-be-edited-in-place)
- [42: What is a prompt commit hash used for?](#42-what-is-a-prompt-commit-hash-used-for)
- [43: What is a common place where prompts get duplicated?](#43-what-is-a-common-place-where-prompts-get-duplicated)
- [44: What is a prompt-level setting, besides the text?](#44-what-is-a-prompt-level-setting-besides-the-text)
- [45: What is a prompt cache in the client?](#45-what-is-a-prompt-cache-in-the-client)
- [46: What is a prompt SDK?](#46-what-is-a-prompt-sdk)
- [47: Name three hosted tools that offer prompt management.](#47-name-three-hosted-tools-that-offer-prompt-management)
- [48: What is the purpose of a prompt tag in LangSmith?](#48-what-is-the-purpose-of-a-prompt-tag-in-langsmith)
- [49: What is the purpose of a release label in PromptLayer?](#49-what-is-the-purpose-of-a-release-label-in-promptlayer)
- [50: What is the purpose of a label in Langfuse?](#50-what-is-the-purpose-of-a-label-in-langfuse)

### Moderate Questions (51-100)

- [51: How would you structure a prompts folder in a Node.js repository?](#51-how-would-you-structure-a-prompts-folder-in-a-nodejs-repository)
- [52: How would you build a small file-based prompt registry?](#52-how-would-you-build-a-small-file-based-prompt-registry)
- [53: How do you choose between prompts in git and a hosted prompt tool?](#53-how-do-you-choose-between-prompts-in-git-and-a-hosted-prompt-tool)
- [54: When should an application load prompts: at startup or per request?](#54-when-should-an-application-load-prompts-at-startup-or-per-request)
- [55: How does Langfuse fetch a prompt by label?](#55-how-does-langfuse-fetch-a-prompt-by-label)
- [56: How does LangSmith pull a prompt by commit tag?](#56-how-does-langsmith-pull-a-prompt-by-commit-tag)
- [57: How does PromptLayer fetch a template by release label?](#57-how-does-promptlayer-fetch-a-template-by-release-label)
- [58: What is a promotion flow for prompts?](#58-what-is-a-promotion-flow-for-prompts)
- [59: How do you implement labels in a file-based registry?](#59-how-do-you-implement-labels-in-a-file-based-registry)
- [60: How do you pin a prompt version in production configuration?](#60-how-do-you-pin-a-prompt-version-in-production-configuration)
- [61: How do you roll out a new prompt version with a canary?](#61-how-do-you-roll-out-a-new-prompt-version-with-a-canary)
- [62: How do you split traffic between two prompt versions in Node.js?](#62-how-do-you-split-traffic-between-two-prompt-versions-in-nodejs)
- [63: What metrics do you compare in a prompt A/B test?](#63-what-metrics-do-you-compare-in-a-prompt-ab-test)
- [64: How do you stop a bad prompt quickly in production?](#64-how-do-you-stop-a-bad-prompt-quickly-in-production)
- [65: How do you roll back a prompt in a hosted registry?](#65-how-do-you-roll-back-a-prompt-in-a-hosted-registry)
- [66: How do you roll back a file-based prompt?](#66-how-do-you-roll-back-a-file-based-prompt)
- [67: How do you log the prompt version with each LLM call?](#67-how-do-you-log-the-prompt-version-with-each-llm-call)
- [68: How do you use prompt versions in traces?](#68-how-do-you-use-prompt-versions-in-traces)
- [69: How do you compare two prompt versions with promptfoo?](#69-how-do-you-compare-two-prompt-versions-with-promptfoo)
- [70: How do you run promptfoo in GitHub Actions on pull requests?](#70-how-do-you-run-promptfoo-in-github-actions-on-pull-requests)
- [71: What is an eval gate in CI?](#71-what-is-an-eval-gate-in-ci)
- [72: How do you choose the threshold for an eval gate?](#72-how-do-you-choose-the-threshold-for-an-eval-gate)
- [73: How do you keep prompt evals from being flaky?](#73-how-do-you-keep-prompt-evals-from-being-flaky)
- [74: Which assertions can you use without an LLM judge?](#74-which-assertions-can-you-use-without-an-llm-judge)
- [75: What are the risks of using an LLM as a judge in tests?](#75-what-are-the-risks-of-using-an-llm-as-a-judge-in-tests)
- [76: How do you handle user input inside a prompt template safely?](#76-how-do-you-handle-user-input-inside-a-prompt-template-safely)
- [77: How do you version a prompt that includes a JSON schema or tool definitions?](#77-how-do-you-version-a-prompt-that-includes-a-json-schema-or-tool-definitions)
- [78: Should the model name be part of the prompt version?](#78-should-the-model-name-be-part-of-the-prompt-version)
- [79: How do you manage prompts for several languages?](#79-how-do-you-manage-prompts-for-several-languages)
- [80: What happens when a prompt change alters the output format that code depends on?](#80-what-happens-when-a-prompt-change-alters-the-output-format-that-code-depends-on)
- [81: How do you handle old prompt versions that expect an old output schema?](#81-how-do-you-handle-old-prompt-versions-that-expect-an-old-output-schema)
- [82: How should secrets be handled in prompt management?](#82-how-should-secrets-be-handled-in-prompt-management)
- [83: How do you share a prompt between two services?](#83-how-do-you-share-a-prompt-between-two-services)
- [84: How do you test that a prompt template renders correctly in Node.js?](#84-how-do-you-test-that-a-prompt-template-renders-correctly-in-nodejs)
- [85: How should you write a prompt changelog entry?](#85-how-should-you-write-a-prompt-changelog-entry)
- [86: What belongs on a prompt review checklist?](#86-what-belongs-on-a-prompt-review-checklist)
- [87: How do you migrate prompts from code strings into a registry?](#87-how-do-you-migrate-prompts-from-code-strings-into-a-registry)
- [88: How do you handle prompts that vary by tenant or customer?](#88-how-do-you-handle-prompts-that-vary-by-tenant-or-customer)
- [89: How do you cache prompt fetches in Node.js with a time-to-live?](#89-how-do-you-cache-prompt-fetches-in-nodejs-with-a-time-to-live)
- [90: What should the application do when the prompt registry is down?](#90-what-should-the-application-do-when-the-prompt-registry-is-down)
- [91: What is a shadow run for a prompt version?](#91-what-is-a-shadow-run-for-a-prompt-version)
- [92: How do feature flags and prompt versions work together?](#92-how-do-feature-flags-and-prompt-versions-work-together)
- [93: How do you compare two prompt versions on a golden set?](#93-how-do-you-compare-two-prompt-versions-on-a-golden-set)
- [94: Why store prompt outputs for regression review?](#94-why-store-prompt-outputs-for-regression-review)
- [95: How do you name prompts and versions consistently?](#95-how-do-you-name-prompts-and-versions-consistently)
- [96: How do you retire an old prompt version?](#96-how-do-you-retire-an-old-prompt-version)
- [97: How do you manage prompts in a monorepo?](#97-how-do-you-manage-prompts-in-a-monorepo)
- [98: How does a prompt change affect cost?](#98-how-does-a-prompt-change-affect-cost)
- [99: How do you measure the token count of a prompt version in Node.js?](#99-how-do-you-measure-the-token-count-of-a-prompt-version-in-nodejs)
- [100: How do you apply code review rules to prompt changes on GitHub?](#100-how-do-you-apply-code-review-rules-to-prompt-changes-on-github)

### Advanced Questions (101-150)

- [101: How would you design a prompt versioning system for a product with many teams?](#101-how-would-you-design-a-prompt-versioning-system-for-a-product-with-many-teams)
- [102: Can you guarantee that a prompt version gives the same output every time?](#102-can-you-guarantee-that-a-prompt-version-gives-the-same-output-every-time)
- [103: How would you implement content-addressed prompt storage in Node.js?](#103-how-would-you-implement-content-addressed-prompt-storage-in-nodejs)
- [104: How do you make label moves atomic?](#104-how-do-you-make-label-moves-atomic)
- [105: How do you handle two people editing the same prompt in a hosted tool?](#105-how-do-you-handle-two-people-editing-the-same-prompt-in-a-hosted-tool)
- [106: How do you design an A/B test for prompts with statistical rigor?](#106-how-do-you-design-an-ab-test-for-prompts-with-statistical-rigor)
- [107: How do you pick the sample size for a prompt A/B test?](#107-how-do-you-pick-the-sample-size-for-a-prompt-ab-test)
- [108: What biases can distort a prompt A/B test?](#108-what-biases-can-distort-a-prompt-ab-test)
- [109: How do you version eval datasets together with prompts?](#109-how-do-you-version-eval-datasets-together-with-prompts)
- [110: How do you stop teams from overfitting prompts to the golden set?](#110-how-do-you-stop-teams-from-overfitting-prompts-to-the-golden-set)
- [111: How would you design a canary rollout with automatic rollback?](#111-how-would-you-design-a-canary-rollout-with-automatic-rollback)
- [112: How would you implement a circuit breaker that reverts to the last good prompt?](#112-how-would-you-implement-a-circuit-breaker-that-reverts-to-the-last-good-prompt)
- [113: What are the security risks of a prompt management UI?](#113-what-are-the-security-risks-of-a-prompt-management-ui)
- [114: How do you make prompt changes auditable for compliance?](#114-how-do-you-make-prompt-changes-auditable-for-compliance)
- [115: How do you handle personal data in prompt logs and traces?](#115-how-do-you-handle-personal-data-in-prompt-logs-and-traces)
- [116: How do you version prompts built from partials?](#116-how-do-you-version-prompts-built-from-partials)
- [117: How do you resolve prompt partial dependencies and detect cycles?](#117-how-do-you-resolve-prompt-partial-dependencies-and-detect-cycles)
- [118: How do you manage a compatibility matrix between prompts and models?](#118-how-do-you-manage-a-compatibility-matrix-between-prompts-and-models)
- [119: How do you migrate a prompt to a new model?](#119-how-do-you-migrate-a-prompt-to-a-new-model)
- [120: How do you handle locale and tenant variants without a version explosion?](#120-how-do-you-handle-locale-and-tenant-variants-without-a-version-explosion)
- [121: How do you connect offline prompt evals with business impact?](#121-how-do-you-connect-offline-prompt-evals-with-business-impact)
- [122: How do you run online evaluation with user feedback tied to prompt versions?](#122-how-do-you-run-online-evaluation-with-user-feedback-tied-to-prompt-versions)
- [123: How do you keep automatic prompt optimization results versioned?](#123-how-do-you-keep-automatic-prompt-optimization-results-versioned)
- [124: What happens when a prompt version changes in the middle of a long agent session?](#124-what-happens-when-a-prompt-version-changes-in-the-middle-of-a-long-agent-session)
- [125: How would you design the database model for prompt versions in Postgres?](#125-how-would-you-design-the-database-model-for-prompt-versions-in-postgres)
- [126: How do you distribute prompts across regions and invalidate caches?](#126-how-do-you-distribute-prompts-across-regions-and-invalidate-caches)
- [127: How do you stop someone from bypassing the eval gate?](#127-how-do-you-stop-someone-from-bypassing-the-eval-gate)
- [128: How do you keep flaky tests from blocking every merge?](#128-how-do-you-keep-flaky-tests-from-blocking-every-merge)
- [129: How do you control the cost of eval runs in CI?](#129-how-do-you-control-the-cost-of-eval-runs-in-ci)
- [130: How do you version few-shot examples that live inside a prompt?](#130-how-do-you-version-few-shot-examples-that-live-inside-a-prompt)
- [131: How do you version output schemas together with prompts?](#131-how-do-you-version-output-schemas-together-with-prompts)
- [132: How do you version tool definitions that a prompt refers to?](#132-how-do-you-version-tool-definitions-that-a-prompt-refers-to)
- [133: How do provider prompt caches interact with prompt versioning?](#133-how-do-provider-prompt-caches-interact-with-prompt-versioning)
- [134: How do you roll back a prompt that depends on a changed tool?](#134-how-do-you-roll-back-a-prompt-that-depends-on-a-changed-tool)
- [135: How do you migrate prompts from a hosted tool to self-hosted storage?](#135-how-do-you-migrate-prompts-from-a-hosted-tool-to-self-hosted-storage)
- [136: What service levels should a prompt management service have?](#136-what-service-levels-should-a-prompt-management-service-have)
- [137: What do you do when a prompt passes evals but fails in production?](#137-what-do-you-do-when-a-prompt-passes-evals-but-fails-in-production)
- [138: How do you separate labels, environments and tenant overrides?](#138-how-do-you-separate-labels-environments-and-tenant-overrides)
- [139: How do you add human approval to a prompt rollout?](#139-how-do-you-add-human-approval-to-a-prompt-rollout)
- [140: How do you generate a prompt changelog from git history automatically?](#140-how-do-you-generate-a-prompt-changelog-from-git-history-automatically)
- [141: How do you enforce that every LLM call logs the prompt name and version?](#141-how-do-you-enforce-that-every-llm-call-logs-the-prompt-name-and-version)
- [142: How do you find dead prompt versions?](#142-how-do-you-find-dead-prompt-versions)
- [143: How do you handle a high request rate for prompt lookups?](#143-how-do-you-handle-a-high-request-rate-for-prompt-lookups)
- [144: How do you test a rollback procedure?](#144-how-do-you-test-a-rollback-procedure)
- [145: How do you manage prompts across several LLM providers?](#145-how-do-you-manage-prompts-across-several-llm-providers)
- [146: What is a prompt contract and how do you enforce it?](#146-what-is-a-prompt-contract-and-how-do-you-enforce-it)
- [147: How would you design a prompt rollout for a regulated product?](#147-how-would-you-design-a-prompt-rollout-for-a-regulated-product)
- [148: How do you compare two prompt versions by preference rather than by score?](#148-how-do-you-compare-two-prompt-versions-by-preference-rather-than-by-score)
- [149: Scenario: a product manager edited a production prompt in the UI and output parsing broke. How do you prevent this?](#149-scenario-a-product-manager-edited-a-production-prompt-in-the-ui-and-output-parsing-broke-how-do-you-prevent-this)
- [150: Scenario: walk through how you would ship a new prompt version from a pull request to 100 percent of traffic.](#150-scenario-walk-through-how-you-would-ship-a-new-prompt-version-from-a-pull-request-to-100-percent-of-traffic)

---

# Easy Questions (1-50)

## 1: What is prompt versioning?

Prompt versioning is the practice of keeping a history of every change made to a prompt, so each version has a fixed text, a date, an author and a reason for the change. With versions you can say exactly which prompt text produced a given output, compare two versions, and go back to an older one when a change makes things worse.

## 2: Why should prompts be treated like code?

A prompt decides how the application behaves, just like a function does. A small wording change can break output parsing, change tone or raise costs. Treating prompts like code means they live in version control, go through review, get tests, and are deployed in a controlled way instead of being edited live.

## 3: What is prompt management?

Prompt management is the wider set of practices and tools used to store, organize, version, test, deploy and monitor prompts. It covers where prompts live, how the application loads them, who can change them, how changes are tested, and how production traffic is routed to a chosen version.

## 4: What problems come from keeping prompts as plain strings in the source code?

Prompts hidden in string literals are hard to find and review, and a change needs a full code deploy. Non-engineers such as product managers or domain experts cannot easily edit them. Copies of the same prompt often drift apart across services. There is also no record of which text was live at a given time unless you rebuild that from git history.

## 5: What is a prompt template?

A prompt template is prompt text with named placeholders that are filled in at run time. For example, `Summarize the following article for a {{audience}} reader: {{article}}` is a template with two variables. The template is the versioned asset, and each request fills in the values.

## 6: What is a variable in a prompt template?

A variable is a named slot in a template, such as `customerName` or `ticketText`. The application supplies a value for each slot when it renders the prompt. Good practice is to fail loudly when a required variable is missing instead of sending the model a half-filled prompt.

## 7: What is the difference between a prompt and a prompt template?

A prompt template is the stored, reusable text with placeholders. A prompt is the final string sent to the model after the placeholders are filled in for one specific request. Versioning applies to the template. Logs should record the template version and, when it is useful, the rendered prompt or a hash of it.

## 8: What is a prompt registry?

A prompt registry is a central place where prompts are stored and looked up by name and version. Applications ask the registry for a prompt, usually by name plus a label such as `production`, instead of holding the text themselves. Hosted tools like Langfuse, LangSmith and PromptLayer offer a registry, and teams can also build a simple one on top of files or a database.

## 9: Where can you store prompts?

Common places are plain files in git (for example `prompts/support/triage.md`), a database table, a hosted prompt management service, or a combination. Git gives you code review and history for free. A hosted tool gives you a UI for non-engineers, labels and built-in tracing. A database gives you runtime edits but needs its own audit trail.

## 10: What are the common ways to identify a prompt version?

Teams use sequential numbers (version 1, 2, 3), semantic versions (1.2.0), content hashes (a SHA-256 of the text), or git commit hashes. Sequential numbers are easy to read. Content hashes prove that two copies are identical. Git commit hashes tie a prompt to the code commit that shipped it.

## 11: What is a content hash for a prompt and how do you compute one in Node.js?

A content hash is a digest of the prompt text, so the same text always gives the same hash and any change gives a different one. You can compute it with the built-in `crypto` module:

```javascript
import { createHash } from "node:crypto";

export function promptHash(text) {
  return createHash("sha256").update(text, "utf8").digest("hex");
}

console.log(promptHash("Summarize this ticket.").slice(0, 12));
```

Store the hash next to each version so you can confirm that the live text matches the recorded version.

## 12: What is a label on a prompt version?

A label is a human-readable name that points to a version, such as `production`, `staging` or `candidate`. The application asks for the label, and the registry resolves it to a version number. Moving a label to another version changes what production uses without a code change.

## 13: What is the difference between the production label and the latest version?

`latest` is the newest version that was saved, even if nobody has tested it. `production` is the version the team has approved for live traffic. Applications should normally ask for the approved label, not `latest`, so an untested draft never reaches users.

## 14: What is a prompt changelog?

A prompt changelog is a short record of what changed in each version and why, for example "Added a rule to refuse refund requests above 500 dollars. Fixes tone issue from ticket 812." It helps reviewers, support staff and future engineers understand why the text looks the way it does.

## 15: Why should each LLM call log the prompt version it used?

Without the version in the logs you cannot tell whether a quality change came from the prompt, the model, the input data or the code. Logging the prompt name and version with each call lets you filter traces, compare error rates between versions, and find the exact text involved in an incident.

## 16: What is a prompt diff and why do reviewers look at it?

A prompt diff shows the added and removed lines between two versions, the same as a code diff. Reviewers use it to spot accidental edits, removed constraints, changed output format instructions or a new policy that needs approval. Small wording changes can have big effects, so a diff is the first step of review.

## 17: How do you organize prompts as files in a Node.js repository?

Keep one file per prompt in a folder grouped by feature, such as `prompts/support/triage.md` or `prompts/search/rewrite-query.txt`. Use the file name as the prompt name. Keep a small index or a loader that maps names to files, so the code never builds file paths by hand in many places.

## 18: How do you load a prompt file and fill in its variables in Node.js?

Read the file once, then replace each placeholder. Throw if a placeholder has no value, so missing data is caught early:

```javascript
import { readFile } from "node:fs/promises";

export async function renderPrompt(filePath, values) {
  const template = await readFile(filePath, "utf8");
  return template.replace(/\{\{(\w+)\}\}/g, (match, name) => {
    if (!(name in values)) {
      throw new Error(`Missing value for ${name} in ${filePath}`);
    }
    return String(values[name]);
  });
}
```

## 19: What is the difference between a system prompt and a user prompt in a stored template?

A system prompt holds the standing instructions, such as the role, rules and output format. A user prompt holds the request for one turn, often with user input inserted. Stored templates usually keep them as separate assets or as clearly separated sections, so a change to the rules does not mix with changes to the request wording.

## 20: What is a rollback in prompt management?

A rollback sends traffic back to an earlier version that is known to work. In a registry it is done by moving the `production` label to the previous version. In git-based setups it is done by reverting the commit that changed the prompt file and deploying. A good rollback takes minutes and needs no code change.

## 21: What is a fallback prompt?

A fallback prompt is a bundled copy of a prompt that the application uses when the registry cannot be reached or the requested label does not exist. It keeps the feature working during an outage, though it may be an older version. Many SDKs let you pass a fallback value directly in the fetch call.

## 22: What is an eval in the context of prompt management?

An eval is a repeatable test that runs a prompt on a set of inputs and scores the outputs. The score can come from exact checks, regular expressions, JSON validation or an LLM judge. Evals let you compare prompt versions with numbers instead of opinions before you promote one.

## 23: What is a golden dataset?

A golden dataset is a fixed set of inputs with expected outputs or grading notes, approved by the team. It is the reference set you run every prompt version against. Keep it in version control, and add new examples when production shows a failure you did not test for.

## 24: What is prompt drift?

Prompt drift is the gradual change in behavior that happens when a prompt's text is edited many times without review, when copies of a prompt diverge across services, or when the model behind the prompt changes. Versioning, single sources of truth and regular evals help catch drift early.

## 25: What is the difference between a prompt version and a model version?

A prompt version is the text you wrote. A model version is the specific model the provider serves, such as a dated snapshot or an alias. The same prompt can behave differently on two model versions. A complete record of a production call needs both the prompt version and the model name.

## 26: Why should prompt changes go through a pull request?

A pull request gives a second person the chance to read the diff, check the intent, ask for an eval run and approve the change. It also links the change to a ticket and to the CI results. This is the same reason code goes through review, and it works for prompts for the same reasons.

## 27: What metadata should each prompt version have?

At minimum: the prompt name, the version identifier, the author, the creation date, the change note, and the model it was tested on. Many teams also store the eval score, the owner and the environments where it is live. The metadata lets anyone answer "who changed this, when, and why" without digging through chat history.

## 28: What is an immutable prompt version?

An immutable version never changes after it is saved. If you need a different text, you create a new version. Immutability makes a version a reliable reference for logs, evals and rollbacks, because the text behind a version number is always the same.

## 29: What does pinning a prompt version mean?

Pinning means the application asks for one exact version, such as version 7, rather than a moving label like `production`. A pinned version never changes under you, which gives reproducible behavior. The trade-off is that you must update the pin yourself to get a new prompt.

## 30: What does promoting a prompt version mean?

Promoting a version means moving it to the next environment or label after it passes review and tests, for example from `staging` to `production`. In a registry this is a label change. In git it is a merge or a release tag. Promotion is the gate between "saved" and "live".

## 31: What are environments in prompt management?

Environments are separate stages where prompts run, such as development, staging and production. Each environment can point to a different version. This lets a team test a new version in staging with realistic traffic before users see it.

## 32: What can go wrong when a prompt change is not tested?

The change can break output parsing, remove a safety rule, raise token cost, change tone, or fail on edge cases the author did not think about. Because the change was small in the editor, nobody notices until users complain. An eval run before merge catches many of these problems.

## 33: What is a prompt lint check?

A prompt lint check is an automatic rule that flags common problems in a prompt file, such as a variable with no value, an unused variable, an empty section, or a banned phrase. You run it in CI with the same pull request checks as code linting.

## 34: How do you find missing variables in a prompt template in Node.js?

Extract the placeholder names with a regular expression and compare them with the keys you pass:

```javascript
export function findPlaceholders(template) {
  return [...template.matchAll(/\{\{(\w+)\}\}/g)].map((m) => m[1]);
}

export function missingVariables(template, values) {
  return findPlaceholders(template).filter((name) => !(name in values));
}
```

Run this in a test for every prompt file so a broken template fails before deploy.

## 35: What is the difference between a prompt name and a prompt ID?

The name is a human-readable key, such as `support-triage`, that people use in code and in the UI. The ID is a system-generated value, often a UUID, that stays the same even if the name is changed. Hosted tools may expose both, and integrations should store the one that the API expects for lookups.

## 36: What is a prompt owner?

A prompt owner is the person or team responsible for a prompt's behavior, reviews and evals. Ownership matters when a change breaks production, because someone must decide whether to roll back or fix forward. Many teams record the owner in the prompt metadata and in a CODEOWNERS file.

## 37: What is a prompt test case?

A prompt test case is one input, plus the checks that the output must pass. For a JSON-producing prompt, a test case may say that the output must be valid JSON with a `priority` field from a fixed list. Test cases are the unit of prompt testing, just as unit tests are for functions.

## 38: What is a shared prompt partial?

A partial is a piece of prompt text, such as a safety policy paragraph or a tone guide, that several templates include. Partials avoid copy and paste, so one fix updates every template that uses them. They also need their own versions, because changing a partial changes many prompts at once.

## 39: What is the difference between a label and a version number?

A version number is fixed and identifies one saved text. A label is a movable pointer to one version number. Code that asks for a label gets whatever version the label points to at the time of the call. Code that asks for a version number always gets the same text.

## 40: What does "prompt as configuration" mean?

It means the prompt is data that can be changed without a code deploy, much like a feature flag or a config value. The application reads the prompt at run time from a source that is versioned and reviewed. This separates the rate of change of the prompt from the rate of change of the code.

## 41: Why should a published prompt version not be edited in place?

Editing it in place removes the link between a version number and its text. Logs, evals and past incidents that cite that version would now point to different content. The safe rule is to save a new version for every change, even a one-character fix.

## 42: What is a prompt commit hash used for?

In git-based prompt storage, the commit hash identifies the exact content of every prompt file at that point in history. You can record the hash in your logs and later check out that commit to see the full prompt set that was live. LangSmith also lets you pull a prompt by commit hash.

## 43: What is a common place where prompts get duplicated?

Duplicates often appear in several services that each call the same model for the same job, in old notebooks, in a copy inside the frontend bundle, and in a support tool. Each copy then drifts. Search the repo for the opening words of a prompt to find copies before you start a registry migration.

## 44: What is a prompt-level setting, besides the text?

Settings include the model name, temperature, maximum output tokens, the output format and tool definitions. A complete prompt version should store these settings with the text, because the same words can produce different results at a different temperature or on another model.

## 45: What is a prompt cache in the client?

A prompt cache is an in-memory store in the application that keeps fetched prompts for a short time, so each request does not call the registry. It reduces latency and load. The cache needs a time-to-live, so updated labels reach the application within a known delay.

## 46: What is a prompt SDK?

A prompt SDK is a client library that fetches prompts from a registry, fills in variables, and often sends trace data with the prompt name and version. Langfuse, LangSmith and PromptLayer each provide one. Using the SDK keeps the lookup logic in one place instead of in every service.

## 47: Name three hosted tools that offer prompt management.

Langfuse, LangSmith (its prompt hub) and PromptLayer (its prompt registry) are common choices. Each one stores prompt versions, supports labels or tags, and connects to tracing. Compare them on pricing, self-hosting options, data residency and how well they fit your stack.

## 48: What is the purpose of a prompt tag in LangSmith?

A commit tag in LangSmith is a human-readable name that points to a prompt commit, such as `production`. Applications can pull a prompt with a tag, so the tag can move to a new commit without a code change. Tags are changed by prompt owners.

## 49: What is the purpose of a release label in PromptLayer?

A release label, such as `prod` or `staging`, is attached to one version of a prompt template. The SDK can ask for a template by label, so the application gets the version that carries that label. Labels are moved in the UI or through the API to promote or roll back a version.

## 50: What is the purpose of a label in Langfuse?

A label in Langfuse marks a prompt version, such as `production`, `staging` or a custom name. When the SDK asks for a prompt by label, it receives the version that carries that label. If no label or version is given, Langfuse serves the version with the `production` label.

# Moderate Questions (51-100)

## 51: How would you structure a prompts folder in a Node.js repository?

Group prompts by feature or team, and give each file a name that matches its prompt key. A layout like `prompts/support/triage.system.md`, `prompts/support/triage.user.md` and `prompts/search/rewrite-query.md` is easy to browse. Keep a `versions.json` or a `labels.json` file next to the prompts folder, and put the loader and its tests in the application code, not beside the prompt text.

## 52: How would you build a small file-based prompt registry?

Store each version as its own immutable file, for example `prompts/triage/v3.md`, and keep a `labels.json` file that maps labels to version numbers. The loader reads the label, resolves it to a file, and renders the template. Changing the label file is the promotion step, and it goes through a pull request like any other change.

```javascript
import { readFile } from "node:fs/promises";
import { join } from "node:path";

const PROMPT_DIR = new URL("../prompts/", import.meta.url).pathname;

export async function getPrompt(name, label = "production") {
  const labels = JSON.parse(
    await readFile(join(PROMPT_DIR, "labels.json"), "utf8"),
  );
  const version = labels[name]?.[label];
  if (version === undefined) {
    throw new Error(`No "${label}" label for prompt ${name}`);
  }
  const text = await readFile(join(PROMPT_DIR, name, `v${version}.md`), "utf8");
  return { name, version, text };
}
```

## 53: How do you choose between prompts in git and a hosted prompt tool?

Git is a good choice when engineers own the prompts, changes are infrequent, and code review is the main control. A hosted tool fits when product or domain experts edit prompts often, you need a UI, or you want traces linked to versions. Many teams start with git and move to a hosted tool once the number of prompts and editors grows.

## 54: When should an application load prompts: at startup or per request?

Loading at startup is simple and fast, but changes need a restart or a reload signal. Loading per request always gets the newest label, but costs a lookup each time, so most teams use a cache with a short time-to-live. Choose based on how often prompts change and how fast a change must reach users.

## 55: How does Langfuse fetch a prompt by label?

The Langfuse SDK takes a prompt name and an optional label or version. Without either, it returns the version with the `production` label. The JavaScript call has the form `langfuse.prompt.get(name, { label })`. If no version carries the label, the request fails, unless you supply a fallback prompt. Passing both a label and a version is an error.

## 56: How does LangSmith pull a prompt by commit tag?

LangSmith lets you pull a prompt by name and tag, for example `name:production`, or by commit hash. A tag is a movable pointer to a commit, so the code keeps the same reference while the version changes. Only prompt owners can change tags. The Python SDK caches pulled prompts, so you may need its skip-cache option when you need a fresh copy right after a tag move.

## 57: How does PromptLayer fetch a template by release label?

PromptLayer lets you attach release labels, such as `prod`, to a template version in the Prompt Registry. The SDK's template getter accepts a `label` option, so the application gets the version that carries that label. The REST endpoint for templates also accepts a label in the request body. Check the current API reference before you write the call, since field names change over time.

## 58: What is a promotion flow for prompts?

A promotion flow moves a version through stages: a draft is saved, evals run, a reviewer approves, the version is set on `staging`, a smoke test passes, and then it is moved to `production`. Each step is recorded. The flow works the same whether the registry is git, a database or a hosted tool.

## 59: How do you implement labels in a file-based registry?

Keep a map from prompt name to label to version, as in the `labels.json` example above. Updating a label is a change to that file, which you review and merge. To avoid partial updates, write the whole file at once and keep it valid JSON, and validate it in CI.

## 60: How do you pin a prompt version in production configuration?

Put the exact version in the deploy configuration, for example `PROMPT_TRIAGE_VERSION=3`, and read it at startup. The application then loads version 3 every time, and an update is a config change that goes through the same deploy process as code. Pinning trades convenience for predictability.

## 61: How do you roll out a new prompt version with a canary?

Send a small share of traffic, such as 5 percent, to the new version and the rest to the current one. Watch error rates, parsing failures, latency, token cost and any quality signal. If the metrics hold for a set period, increase the share in steps. If they do not, send all traffic back.

## 62: How do you split traffic between two prompt versions in Node.js?

Assign each user or request to a bucket by hashing a stable key, so the same user always gets the same version. This avoids users seeing both versions in one session:

```javascript
import { createHash } from "node:crypto";

export function pickVariant(userId, experiment, percentB) {
  const digest = createHash("sha256")
    .update(`${experiment}:${userId}`)
    .digest();
  const bucket = digest.readUInt32BE(0) % 100;
  return bucket < percentB ? "B" : "A";
}

console.log(pickVariant("user-42", "triage-v4", 10));
```

Log the experiment name and the variant with each call.

## 63: What metrics do you compare in a prompt A/B test?

Compare the primary quality metric, such as resolution rate or a judged quality score, and the guardrail metrics, such as parse failures, refusals, latency and cost per call. Also compare the rate of user actions that signal trouble, such as retries or escalations. Decide the metrics before the test starts, so you do not pick the one that favors your version.

## 64: How do you stop a bad prompt quickly in production?

Move the production label back to the last good version, or switch the feature flag that routes to the new prompt. Both are config or label changes and do not need a code deploy. Keep a runbook that names who has permission to do this and how to confirm the rollback worked.

## 65: How do you roll back a prompt in a hosted registry?

Move the production label to the previous version through the UI or the API. Then confirm that new traces show the older version name. Keep the bad version saved, so you can fix it and test again, and record the incident in the changelog.

## 66: How do you roll back a file-based prompt?

Revert the pull request that changed the prompt or the labels file, and deploy. If the registry reads the label file at run time, reverting the file change and letting the service reload is enough. Test the rollback path in staging, the same as the forward path.

## 67: How do you log the prompt version with each LLM call?

Attach the prompt name, version and label to the trace or log entry for each call, next to the model name and token counts. Most tracing SDKs accept custom metadata for this. The fields should be consistent across services so dashboards can group by them.

```javascript
export function logPromptUse(logger, prompt, model, usage) {
  logger.info({
    event: "llm_call",
    promptName: prompt.name,
    promptVersion: prompt.version,
    model,
    inputTokens: usage.inputTokens,
    outputTokens: usage.outputTokens,
  });
}
```

## 68: How do you use prompt versions in traces?

Tag each trace with the prompt name and version so you can filter a dashboard to one version and see its error rate, latency and cost. When you compare versions, look at the same time window and the same kind of traffic. Traces linked to prompt versions also let you open a failing call and see the exact template that was used.

## 69: How do you compare two prompt versions with promptfoo?

Write a `promptfooconfig.yaml` file that lists both prompt files under `prompts`, the model under `providers`, and the test cases with assertions under `tests`. Running `npx promptfoo@latest eval` renders each prompt against each test and reports the results in a table. You can then open the web viewer to see the outputs side by side.

## 70: How do you run promptfoo in GitHub Actions on pull requests?

Use the `promptfoo/promptfoo-action` GitHub Action in a workflow that runs on pull requests that change the prompt files. Pass the prompt files, the config path and the API key from repository secrets. Check the action's README for the current major version and its inputs, because examples online use different tags.

## 71: What is an eval gate in CI?

An eval gate is a required check in the pull request that runs the eval suite and fails the build when scores fall below a threshold. It prevents a prompt change that makes quality worse from being merged. Its value depends on a good test set and on thresholds set from real data.

## 72: How do you choose the threshold for an eval gate?

Run the current production prompt on the golden set several times and record the score and its spread. Set the threshold a little below the current score, so normal noise does not block good changes, but a real drop does. Revisit the threshold when the test set changes.

## 73: How do you keep prompt evals from being flaky?

Set the temperature to 0 where the provider allows it, use deterministic checks where possible, and run each case more than once when the output varies. Pin the model version, avoid live data in the inputs, and track the score spread over time. Flaky gates train people to ignore failures, so fix flakiness first.

## 74: Which assertions can you use without an LLM judge?

Use exact or partial string checks, regular expressions, JSON parsing and schema validation, length limits, a list of required or forbidden phrases, and a check that a chosen label is one of a fixed set. These checks are fast, free and repeatable. Use them for every rule that can be written as a rule.

## 75: What are the risks of using an LLM as a judge in tests?

An LLM judge costs money, adds latency and can drift when the judge model changes. It can also prefer its own style or longer answers. Calibrate the judge against human labels for a sample, pin the judge model version, and use it only for criteria that rules cannot check.

## 76: How do you handle user input inside a prompt template safely?

Put user input inside clearly marked delimiters, such as XML-style tags, and tell the model to treat the content as data, not instructions. Limit the length of the input and strip control characters. Test the template with injection attempts as part of the eval set. This reduces prompt injection risk but does not remove it.

## 77: How do you version a prompt that includes a JSON schema or tool definitions?

Store the schema and the tool definitions in the same version as the prompt text, or in a version that the prompt version points to. A change to the schema is a breaking change for the code that parses the output, so it needs the same review as the text change. Include the schema in the eval checks.

## 78: Should the model name be part of the prompt version?

The model name should be stored with the prompt version as part of its settings, because a prompt tuned for one model may fail on another. Some teams create a new prompt version when they change the model, even if the text does not change. Logs should record both the prompt version and the model name.

## 79: How do you manage prompts for several languages?

Keep one template per language, or one template with a locale variable and language-specific partials, and version each language separately. Run the eval set for every language, since a prompt that works in English may fail in another language. Agree on which language is the reference when translations disagree.

## 80: What happens when a prompt change alters the output format that code depends on?

The parser breaks or returns wrong values silently. Prevent this by validating every output against a schema in code and in the eval suite, and by treating format changes as breaking changes. When a format must change, deploy the parser that accepts both formats before the prompt that emits the new format.

## 81: How do you handle old prompt versions that expect an old output schema?

Store the schema version with the prompt version, and have the parser choose the schema by version. During a migration, the code accepts both formats until all traffic and cached responses use the new version. Remove the old parser only after the last old version is retired.

## 82: How should secrets be handled in prompt management?

Never put API keys, passwords or customer data in prompt text, since prompts are logged, shared and reviewed. Keep secrets in the environment or a secret manager, and inject only the non-secret values into templates. Scan prompt files in CI for patterns that look like keys.

## 83: How do you share a prompt between two services?

Put the prompt in a shared package or in the registry, and have both services load it by name and label. Avoid copying the text, since copies drift. If the services release on different schedules, pin each one to a version and update the pins on purpose.

## 84: How do you test that a prompt template renders correctly in Node.js?

Use the built-in test runner to render each template with sample values and check the result. Assert that no placeholder remains and that required sections are present. This is quick, and it runs before any model call.

```javascript
import { test } from "node:test";
import assert from "node:assert/strict";
import { renderPrompt } from "../src/prompts.js";

test("triage prompt renders with all values", async () => {
  const text = await renderPrompt("prompts/support/triage.md", {
    ticketText: "My order is late.",
  });
  assert.ok(!/\{\{\w+\}\}/.test(text));
});
```

## 85: How should you write a prompt changelog entry?

Write the version, the date, the author, the reason for the change, and the eval result before and after. Keep it to a few lines, and link the ticket or pull request. Good entries say what changed and why, not only that the prompt was updated.

## 86: What belongs on a prompt review checklist?

The checklist usually asks whether the change has a clear reason, whether the eval suite passed and the scores are recorded, whether the output format is unchanged or the parser is updated, whether secrets and personal data are absent, and whether the rollback plan is clear. Keep it short so reviewers actually use it.

## 87: How do you migrate prompts from code strings into a registry?

Find every prompt in the codebase, give each one a name, and save version 1 with the exact current text. Replace the string in code with a lookup by name and the `production` label, and deploy with the fallback set to the same text. Then add evals for each prompt before you change any of them.

## 88: How do you handle prompts that vary by tenant or customer?

Use one base template with tenant-specific variables or partials, instead of a separate full prompt for each tenant. Store overrides as small, versioned diffs that apply on top of the base. Without this, the number of prompt versions grows with every customer and nobody can review them.

## 89: How do you cache prompt fetches in Node.js with a time-to-live?

Store the fetched prompt with a timestamp, return it while it is fresh, and fetch again after the time-to-live expires. Keep the cache small and make concurrent requests share one fetch. The time-to-live sets how long a label move takes to reach every instance.

```javascript
const cache = new Map();
const TTL_MS = 60_000;

export async function cachedPrompt(key, fetchPrompt) {
  const hit = cache.get(key);
  if (hit && Date.now() - hit.at < TTL_MS) return hit.value;
  const value = await fetchPrompt(key);
  cache.set(key, { value, at: Date.now() });
  return value;
}
```

## 90: What should the application do when the prompt registry is down?

Use the last good copy from the cache if it exists, then fall back to the prompt bundled with the release. Log the fallback so the team knows the service is serving a possibly old version. Do not fail the user request just because a lookup failed, unless the prompt is a safety requirement.

## 91: What is a shadow run for a prompt version?

A shadow run sends real traffic to the new version in the background, stores its output, and does not show it to users. You compare the shadow outputs with the live ones and check parse rates, cost and judged quality. It finds problems before any user is exposed, at the cost of extra model calls.

## 92: How do feature flags and prompt versions work together?

A feature flag decides which prompt name or version an application uses for a given user or account. This lets you turn a prompt on for a group, or off without a deploy. Keep the flag and the prompt label separate, so each can be rolled back on its own.

## 93: How do you compare two prompt versions on a golden set?

Run both versions on the same inputs, with the same model and settings, and score each output with the same checks. Report the average score, the number of cases that got worse, and the number that got better. Look at the worst cases by hand, since an average can hide a serious failure on one important input.

## 94: Why store prompt outputs for regression review?

Stored outputs let you compare a new version with an old one without calling the model again, and let reviewers read real examples. They also help when the judge or checks change, since you can rescore the stored outputs. Keep the stored outputs with the prompt version and the model name, and remove personal data first.

## 95: How do you name prompts and versions consistently?

Use lowercase names with a clear pattern, such as `<area>-<task>`, for example `support-triage`. Use integer versions for the immutable history, and labels such as `production` for the approved pointer. Avoid names that describe a temporary experiment, since they outlive the experiment.

## 96: How do you retire an old prompt version?

Confirm that no label, no pinned config and no cache points to the version, then mark it as archived. Keep the text, so past logs can still be read. Do not delete the version until the retention period for the logs that cite it has passed.

## 97: How do you manage prompts in a monorepo?

Keep prompts next to the service that owns them, and share common partials through a package. Use the same naming and version rules in every package, and run the eval checks in each package's CI job. Changes to shared partials should trigger the tests of every service that uses them.

## 98: How does a prompt change affect cost?

Every change to the prompt adds or removes input tokens on every call, and changes output length. A longer system prompt can raise cost across all traffic even if the change is small. Track the token count per version, and include cost per successful outcome in the promotion review.

## 99: How do you measure the token count of a prompt version in Node.js?

Use the token counting method from the model provider's SDK, since tokenizers differ between models. A rough estimate, such as characters divided by four, is fine for a quick warning in a lint check, but not for a budget. Record the count with the version so cost reports stay accurate over time.

## 100: How do you apply code review rules to prompt changes on GitHub?

Use a CODEOWNERS file to require approval from the prompt owner for changes under `prompts/`. Add a branch protection rule that requires the eval check to pass before merge. This makes the review rule enforced by the platform, not by habit.

# Advanced Questions (101-150)

## 101: How would you design a prompt versioning system for a product with many teams?

Start with one registry and one naming scheme. Each prompt has a single owner, immutable numbered versions, labels for environments, and metadata for the model, settings and eval results. Teams publish through the same pull request and promotion flow, and a central service exposes read-only lookups with caching and fallbacks. The design goal is that any team can find, reuse and roll back any prompt without asking the team that wrote it.

## 102: Can you guarantee that a prompt version gives the same output every time?

No. A prompt version fixes the text and settings, but the provider can change the model behind an alias, sampling can vary even at temperature 0, and the input data changes. You can make behavior reproducible enough for debugging by pinning the model snapshot, storing the rendered prompt, the settings and the output, and by treating the output as one sample. Say this plainly when asked for guarantees.

## 103: How would you implement content-addressed prompt storage in Node.js?

Store each version under its hash, so the key is the content itself. Writing the same text twice gives the same key, and a stored entry can never change without its key changing. Keep a separate mapping from name and label to hash:

```javascript
import { createHash } from "node:crypto";

export class PromptStore {
  constructor() {
    this.blobs = new Map(); // hash -> text
    this.labels = new Map(); // "name:label" -> hash
  }

  save(text) {
    const hash = createHash("sha256").update(text, "utf8").digest("hex");
    this.blobs.set(hash, text);
    return hash;
  }

  setLabel(name, label, hash) {
    if (!this.blobs.has(hash)) throw new Error("Unknown version");
    this.labels.set(`${name}:${label}`, hash);
  }

  resolve(name, label) {
    const hash = this.labels.get(`${name}:${label}`);
    if (!hash) throw new Error(`No ${label} label for ${name}`);
    return { hash, text: this.blobs.get(hash) };
  }
}
```

In a real system the blobs live in object storage or a table, and the label move must be atomic.

## 104: How do you make label moves atomic?

A label move must change one pointer in a single transaction, so readers see either the old version or the new one, never a half-updated set. In a database, use one row per label with a conditional update that checks the expected current version, so two people cannot overwrite each other. Record every move in an append-only audit table with the old value, the new value, the actor and the time.

## 105: How do you handle two people editing the same prompt in a hosted tool?

Use optimistic concurrency. Each save carries the version it was based on, and the server rejects the save if a newer version was created in the meantime. The editor then shows a diff and asks the user to merge. Without this, one edit silently overwrites another, and the team loses a change nobody meant to drop.

## 106: How do you design an A/B test for prompts with statistical rigor?

Define the primary metric and the minimum difference that matters before the test. Estimate the sample size from the metric's variance and the minimum effect, then run until you reach it, not until the result looks good. For binary outcomes such as "resolved", a two-proportion test or a confidence interval on the difference works. Repeated peeking at the results inflates false positives, so use a fixed horizon or a sequential method designed for peeking.

## 107: How do you pick the sample size for a prompt A/B test?

Use the baseline rate, the smallest change you care about, a significance level and a power target, usually 5 percent and 80 percent. For a rate near 50 percent, detecting a change of 5 points needs roughly 1,500 cases per arm. Prompt tests often have heavy tails in cost and length, so also run the estimate on the metric you will actually use.

## 108: What biases can distort a prompt A/B test?

Novelty effects can inflate a new version early on, and users who see the new prompt may behave differently for reasons unrelated to quality. Traffic mix can differ between arms if the split is not random or if one arm gets a different time window. Use stable bucketing, run both arms at the same time, and check that the arms have the same mix of users and request types before reading the result.

## 109: How do you version eval datasets together with prompts?

Give each dataset a version, and record the dataset version in every eval run. A score is only comparable with another score on the same dataset version. When you add cases, create a new dataset version and rerun the current production prompt on it, so the baseline is fresh.

## 110: How do you stop teams from overfitting prompts to the golden set?

Keep a held-out set that prompt authors never see during tuning, and score final candidates only on that set. Rotate cases in from production failures, and check the score on fresh samples each month. If the score rises on the tuning set and stays flat on the held-out set, the prompt has overfit.

## 111: How would you design a canary rollout with automatic rollback?

Define guard metrics such as parse failure rate, error rate, latency and a quality proxy, with thresholds and a minimum sample size. A controller increases the canary share in steps, checks the metrics after each step, and moves the label or the flag back when a metric crosses its threshold. Alert the owner, and require a human to re-enable the rollout after the cause is found.

## 112: How would you implement a circuit breaker that reverts to the last good prompt?

Track the failure rate of the new prompt over a sliding window. When it exceeds a threshold, the breaker opens and routes calls to the last known good version, which is stored as a label. After a cool-down period the breaker sends a small probe through the new version before it closes again. Keep the logic outside the prompt text, so it works for any prompt.

## 113: What are the security risks of a prompt management UI?

Anyone who can edit a prompt can change what the production system says and may be able to leak data or bypass rules through the text. Limit who can edit production labels, require review for changes, and log every edit with the actor. Treat prompt text as code for access control purposes, even when it is stored as data.

## 114: How do you make prompt changes auditable for compliance?

Store an append-only record for each version and each label move, with the actor, the time, the reason, the approval and the eval results. Keep the records for the retention period your rules require, and make them queryable by version. The auditor should be able to answer "what text was live for this customer on this date" from the records alone.

## 115: How do you handle personal data in prompt logs and traces?

Decide which fields are logged in full, which are masked, and which are never logged. Redact personal data before it reaches the trace store, and store only the prompt version and a hash of the rendered input when the raw input is sensitive. Apply the same retention rules to traces as to other customer data.

## 116: How do you version prompts built from partials?

Give each partial its own version, and record the exact partial versions in the composed prompt's metadata. When a partial changes, you can see which composed prompts use the new version and which are still on the old one. Without this, a shared partial change silently alters many prompts at once.

## 117: How do you resolve prompt partial dependencies and detect cycles?

Model the includes as a directed graph, resolve each prompt by walking its includes, and keep a stack of names being resolved. If a name appears twice on the stack, report a cycle with the full path. Run this check in CI, so a broken include fails before merge.

```javascript
export function resolveIncludes(name, loadPartial, stack = []) {
  if (stack.includes(name)) {
    throw new Error(`Include cycle: ${[...stack, name].join(" -> ")}`);
  }
  const text = loadPartial(name);
  const includes = [...text.matchAll(/\{\{include:(\S+?)\}\}/g)].map(
    (m) => m[1],
  );
  const parts = includes.map((child) =>
    resolveIncludes(child, loadPartial, [...stack, name]),
  );
  return text.replace(/\{\{include:\S+?\}\}/g, () => parts.shift());
}
```

## 118: How do you manage a compatibility matrix between prompts and models?

Record which prompt versions have been evaluated on which model snapshots, with scores. When a model is added or updated, run the production prompts on it and update the matrix before any routing change. Block a model switch for a prompt that has no passing result on that model.

## 119: How do you migrate a prompt to a new model?

Treat it as a new prompt version. Run the eval suite on the new model with the current text, then tune the text and settings until the score meets the bar, and record the settings with the version. Use a shadow run or a canary before switching the production label, and keep the old model on the fallback path until the new one has proven itself.

## 120: How do you handle locale and tenant variants without a version explosion?

Store one base version per prompt, plus small typed overrides for locale and tenant, each with its own version. Resolve the final prompt at run time from the base and the overrides, and record the set of versions used in the trace. Limit the number of overrides that a tenant can add, and review them as part of the normal process.

## 121: How do you connect offline prompt evals with business impact?

Offline scores measure what you chose to test, so they only predict business results when the test set matches real traffic. Run a controlled online test, join the prompt version to downstream outcomes such as resolution, conversion or churn, and check whether offline gains track online gains over several releases. Use the offline score as a filter, not as the final decision.

## 122: How do you run online evaluation with user feedback tied to prompt versions?

Tag every feedback event with the trace ID, which links to the prompt version. Aggregate thumbs-up rates, edits and escalations per version, with confidence intervals. Feedback is biased toward users who bother to click, so combine it with a sampled human review.

## 123: How do you keep automatic prompt optimization results versioned?

Each optimizer run should produce candidate versions with the input configuration, the seed, the eval dataset version and the scores. Store the candidates as normal immutable versions, never as overwrites, and promote only after the same review as a human-written change. This keeps the optimizer's output auditable and reproducible.

## 124: What happens when a prompt version changes in the middle of a long agent session?

The session may mix instructions from two versions, which can confuse the model or break tool use. Pin the version when the session starts, and store that version with the session state. Roll forward the new version only for new sessions, unless the migration has been tested for mid-session changes.

## 125: How would you design the database model for prompt versions in Postgres?

Use a `prompts` table for identity, a `prompt_versions` table with an immutable row per version (`id`, `prompt_id`, `version_number`, `body`, `settings` as jsonb, `content_hash`, `created_by`, `created_at`), a `prompt_labels` table with one row per prompt and label pointing to a version, and a `prompt_label_events` audit table. Put a unique constraint on `(prompt_id, version_number)` and on `(prompt_id, label)`. Block updates to `body` with a trigger or with the access rules.

## 126: How do you distribute prompts across regions and invalidate caches?

Replicate the label table to each region, and send the new label through a change feed or a pub/sub message so caches can drop the old entry. Use a short time-to-live as a backstop in case a message is lost. Accept that there is a short window where regions differ, and make the logs record the region and the version.

## 127: How do you stop someone from bypassing the eval gate?

Make the gate a required status check in branch protection, and make only the CI system able to set the production label through a deploy job. Remove the admin override for prompt paths, or require a second approver with a logged reason. Monitor for label moves that did not come from the pipeline.

## 128: How do you keep flaky tests from blocking every merge?

Separate the checks into a deterministic gate that must pass and a statistical check that reports a score. Retry a flaky case a fixed number of times, but record each attempt, so a real regression still shows as one. Quarantine cases that flip often and fix them, instead of ignoring the whole suite.

## 129: How do you control the cost of eval runs in CI?

Run a small smoke set on every pull request, and the full set only on merge to the main branch or on a nightly schedule. Cache the outputs for unchanged prompt and input pairs, and set a budget per run that fails the job when it is exceeded. Use a cheaper judge model where the criteria allow it.

## 130: How do you version few-shot examples that live inside a prompt?

Store the examples as a separate, versioned list that the template includes, instead of hard-coding them in the text. Record the example set version in the prompt metadata. Changing an example is a change to behavior, so it goes through the same eval gate as a text change.

## 131: How do you version output schemas together with prompts?

Give the schema a version number and reference it from the prompt version. The parser selects the schema by version, and the eval suite validates outputs against the schema the prompt version declares. Breaking schema changes need a new prompt version, and the old parser stays until no version uses it.

## 132: How do you version tool definitions that a prompt refers to?

Store tool definitions as versioned assets, and record the tool version in the prompt metadata. When a tool's parameters change, check every prompt that refers to it, since the prompt text may name the old parameters. Test tool calls in the eval suite, not only the text.

## 133: How do provider prompt caches interact with prompt versioning?

Some providers cache the prefix of a request, and the cache is keyed on the exact bytes. Any edit to the start of the system prompt invalidates the cache, which raises cost and latency for a while after the change. Put stable content first, and volatile content last, so most edits affect only the suffix.

## 134: How do you roll back a prompt that depends on a changed tool?

A prompt rollback alone may not work, because the old text may call a tool that no longer accepts the old parameters. Roll back the prompt and the tool version as one unit, using a release that names both versions. Test the pair together in staging before any rollback is needed.

## 135: How do you migrate prompts from a hosted tool to self-hosted storage?

Export every version with its metadata, labels, eval results and audit events, and verify the content hashes after import. Run the old and new sources side by side, comparing the rendered prompts for every label. Switch the SDK or the loader per service, then retire the hosted copy after the logs that cite it are no longer needed.

## 136: What service levels should a prompt management service have?

Set a latency target for label lookups, such as a p99 under a few tens of milliseconds from the cache, and a target for the availability of the lookup path. The more important target is that a registry outage never fails user requests, which the local cache and bundled fallback provide. Track the age of the cached label as a metric.

## 137: What do you do when a prompt passes evals but fails in production?

First, roll back or route away from the version if the failure is severe. Then find the production inputs that failed, add them to the golden set with expected behavior, and check whether the eval checks are too weak or the test set does not match real traffic. Record the gap and change the process, not only the prompt.

## 138: How do you separate labels, environments and tenant overrides?

Labels are movable pointers to versions, environments are the places where labels apply, and overrides are tenant-specific changes on top of a base. Keep them as separate concepts with separate permissions. Mixing them creates cases where a tenant override silently changes what the production label means.

## 139: How do you add human approval to a prompt rollout?

Make the promotion step wait for an approval from a named role, and show the eval results, the diff and the canary plan in the approval request. Record the approver, the time and the decision. Automate the steps that do not need judgment, and reserve the human check for the label move itself.

## 140: How do you generate a prompt changelog from git history automatically?

Use the commit messages or pull request titles, and a small script that reads `git log` for the prompt paths between two tags. Group the entries by prompt name and attach the eval result from CI. Automation saves time, but a human should still write the reason, since commit subjects are often vague.

```javascript
import { execFileSync } from "node:child_process";

export function promptChangelog(from, to, path = "prompts/") {
  const out = execFileSync(
    "git",
    ["log", `${from}..${to}`, "--pretty=format:%h %s", "--", path],
    { encoding: "utf8" },
  );
  return out.split("\n").filter(Boolean);
}
```

## 141: How do you enforce that every LLM call logs the prompt name and version?

Wrap the call in one shared function that requires a prompt object, not a raw string, and writes the name and version to the trace. Add a lint rule or a type check that flags direct calls to the provider SDK outside the wrapper. Test the wrapper with a unit test that checks the log fields.

## 142: How do you find dead prompt versions?

Join the version list with the label table, the config pins and the trace data from the last retention window. A version with no label, no pin and no traffic is a candidate for archiving. Review the list with owners before archiving, since some versions are pinned by batch jobs that run rarely.

## 143: How do you handle a high request rate for prompt lookups?

Keep the lookup in process with a short time-to-live, and use stale-while-revalidate, so a request returns the cached value at once while a background fetch refreshes it. Coalesce concurrent misses into one fetch, and add jitter to the expiry so all instances do not refresh at the same moment. Measure the cache hit rate and the staleness.

## 144: How do you test a rollback procedure?

Run it in staging on a schedule, with a real bad version that fails a check on purpose. Measure the time from the decision to the first trace that shows the old version, and confirm the fallback path works when the registry is unreachable. A rollback that has never been run is a guess.

## 145: How do you manage prompts across several LLM providers?

Keep the prompt text provider-neutral where you can, and store provider-specific overrides as separate versions. Eval each version on each provider you support, and record the results in the compatibility matrix. Expect differences in system prompt handling, tool syntax and output control, and test those explicitly.

## 146: What is a prompt contract and how do you enforce it?

A prompt contract is the set of promises a prompt makes to its callers, such as the input variables, the output schema, the maximum length and the refusal rules. Enforce it with schema tests on the output, a check that the template uses only the declared variables, and a contract version that changes only with a major version bump. Callers depend on the contract, not on the exact wording.

## 147: How would you design a prompt rollout for a regulated product?

Add a documented risk review for each prompt change, a named approver, and the eval results with their dataset versions. Roll out through a staged canary with pre-agreed guard metrics, and keep the full audit trail of versions, labels and approvals for the retention period. Confirm with compliance which changes need a fresh review, such as any change to disclosure or eligibility wording.

## 148: How do you compare two prompt versions by preference rather than by score?

Show a judge or a human reviewer the two outputs for the same input, with the order randomized, and ask which one is better on a defined criterion. Count the wins for each version, and report the win rate with a confidence interval. Randomize the order to remove position bias, and check the agreement between the judge and a human sample.

## 149: Scenario: a product manager edited a production prompt in the UI and output parsing broke. How do you prevent this?

Remove direct production edits. Give editors access to drafts only, and require that a draft goes through the eval gate and a review before a production label can point to it. Add a schema check at the parser that logs and alerts on invalid output, and a fast rollback path for the label. Explain the change to the product manager in terms of the process, not as a blame exercise.

## 150: Scenario: walk through how you would ship a new prompt version from a pull request to 100 percent of traffic.

The author edits the prompt file, adds a changelog line and opens a pull request. CI runs lint checks, the smoke eval and the full eval on the golden set, and the owner reviews the diff and the scores. After merge, the new version is saved as an immutable version and set on `staging`, where a shadow run compares it with production. The deploy job then moves the production label to a canary share of 5 percent, watches the guard metrics, increases to 25, 50 and 100 percent when they hold, and records each step. If a guard metric crosses its threshold at any step, the job moves the label back to the last good version and alerts the owner.
