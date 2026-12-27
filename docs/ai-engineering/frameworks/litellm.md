# LiteLLM Interview Questions and Answers

_Last updated: December 9, 2026_

LiteLLM is an open-source Python SDK and proxy server that gives you one OpenAI-compatible interface to over 100 LLM providers. This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target LiteLLM v1.111.0, the latest stable release at the time of writing. Python examples use the SDK, YAML examples use the proxy config file, and JavaScript examples use the `openai` npm package to call the LiteLLM Proxy (AI Gateway).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is LiteLLM?](#1-what-is-litellm)
- [2: What problem does LiteLLM solve?](#2-what-problem-does-litellm-solve)
- [3: How do you install LiteLLM for Python?](#3-how-do-you-install-litellm-for-python)
- [4: How do you make a basic chat completion call with the SDK?](#4-how-do-you-make-a-basic-chat-completion-call-with-the-sdk)
- [5: What does the provider prefix in a model name mean?](#5-what-does-the-provider-prefix-in-a-model-name-mean)
- [6: What is the response format of completion?](#6-what-is-the-response-format-of-completion)
- [7: What is the difference between completion and acompletion?](#7-what-is-the-difference-between-completion-and-acompletion)
- [8: How do you stream a response with LiteLLM?](#8-how-do-you-stream-a-response-with-litellm)
- [9: What is an embedding call in LiteLLM?](#9-what-is-an-embedding-call-in-litellm)
- [10: What is the LiteLLM Proxy?](#10-what-is-the-litellm-proxy)
- [11: How do you start the proxy with a config file?](#11-how-do-you-start-the-proxy-with-a-config-file)
- [12: What does a minimal proxy config.yaml look like?](#12-what-does-a-minimal-proxy-configyaml-look-like)
- [13: What does os.environ/ mean in the YAML config?](#13-what-does-osenviron-mean-in-the-yaml-config)
- [14: What is the difference between model_name and litellm_params.model?](#14-what-is-the-difference-between-model_name-and-litellm_paramsmodel)
- [15: How do you call the proxy from Node.js with the openai package?](#15-how-do-you-call-the-proxy-from-nodejs-with-the-openai-package)
- [16: Why does the Node.js client use the openai package for LiteLLM?](#16-why-does-the-nodejs-client-use-the-openai-package-for-litellm)
- [17: What is a master key in the proxy?](#17-what-is-a-master-key-in-the-proxy)
- [18: What is a virtual key?](#18-what-is-a-virtual-key)
- [19: How do you create a virtual key?](#19-how-do-you-create-a-virtual-key)
- [20: What is the /v1/models endpoint used for?](#20-what-is-the-v1models-endpoint-used-for)
- [21: What is the difference between a model group and a deployment?](#21-what-is-the-difference-between-a-model-group-and-a-deployment)
- [22: How do you check that the proxy is running?](#22-how-do-you-check-that-the-proxy-is-running)
- [23: What is the drop_params setting?](#23-what-is-the-drop_params-setting)
- [24: What are the two main ways to deploy the proxy?](#24-what-are-the-two-main-ways-to-deploy-the-proxy)
- [25: What does the litellm_settings block control?](#25-what-does-the-litellm_settings-block-control)
- [26: What is a model alias in the proxy config?](#26-what-is-a-model-alias-in-the-proxy-config)
- [27: What is the LiteLLM Admin UI?](#27-what-is-the-litellm-admin-ui)
- [28: How do you send request metadata to LiteLLM?](#28-how-do-you-send-request-metadata-to-litellm)
- [29: What does the user field do in a LiteLLM request?](#29-what-does-the-user-field-do-in-a-litellm-request)
- [30: What is a team in LiteLLM?](#30-what-is-a-team-in-litellm)
- [31: What is a user in LiteLLM?](#31-what-is-a-user-in-litellm)
- [32: What does max_budget do on a key?](#32-what-does-max_budget-do-on-a-key)
- [33: What is rpm_limit and tpm_limit?](#33-what-is-rpm_limit-and-tpm_limit)
- [34: Where can you set rate limits on a model?](#34-where-can-you-set-rate-limits-on-a-model)
- [35: What is the difference between a key limit and a deployment limit?](#35-what-is-the-difference-between-a-key-limit-and-a-deployment-limit)
- [36: What is a fallback in LiteLLM?](#36-what-is-a-fallback-in-litellm)
- [37: How do you configure a fallback in the proxy?](#37-how-do-you-configure-a-fallback-in-the-proxy)
- [38: What is a retry in LiteLLM and when does it happen?](#38-what-is-a-retry-in-litellm-and-when-does-it-happen)
- [39: How do you set the number of retries?](#39-how-do-you-set-the-number-of-retries)
- [40: What is a timeout in the LiteLLM config?](#40-what-is-a-timeout-in-the-litellm-config)
- [41: What is the LiteLLM Router class?](#41-what-is-the-litellm-router-class)
- [42: How do you call a Router asynchronously?](#42-how-do-you-call-a-router-asynchronously)
- [43: What does the model_list argument of Router contain?](#43-what-does-the-model_list-argument-of-router-contain)
- [44: How does the Router choose between deployments in a group?](#44-how-does-the-router-choose-between-deployments-in-a-group)
- [45: What is simple-shuffle routing?](#45-what-is-simple-shuffle-routing)
- [46: What is a weight on a deployment?](#46-what-is-a-weight-on-a-deployment)
- [47: What does allowed_fails do?](#47-what-does-allowed_fails-do)
- [48: What is a cooldown?](#48-what-is-a-cooldown)
- [49: How do you handle an error from LiteLLM in Python?](#49-how-do-you-handle-an-error-from-litellm-in-python)
- [50: What is the difference between an SDK fallback and a proxy fallback?](#50-what-is-the-difference-between-an-sdk-fallback-and-a-proxy-fallback)

### Moderate Questions (51-100)

- [51: How do you configure load balancing across two OpenAI keys in the proxy?](#51-how-do-you-configure-load-balancing-across-two-openai-keys-in-the-proxy)
- [52: How does latency-based-routing work?](#52-how-does-latency-based-routing-work)
- [53: What is least-busy routing?](#53-what-is-least-busy-routing)
- [54: What is usage-based-routing?](#54-what-is-usage-based-routing)
- [55: What is a cost-based routing strategy?](#55-what-is-a-cost-based-routing-strategy)
- [56: How do you pick a routing strategy for a real workload?](#56-how-do-you-pick-a-routing-strategy-for-a-real-workload)
- [57: What is the difference between retries and fallbacks?](#57-what-is-the-difference-between-retries-and-fallbacks)
- [58: What are context_window_fallbacks?](#58-what-are-context_window_fallbacks)
- [59: What are content_policy_fallbacks?](#59-what-are-content_policy_fallbacks)
- [60: How do you add a per-error retry policy?](#60-how-do-you-add-a-per-error-retry-policy)
- [61: What is the cache in LiteLLM?](#61-what-is-the-cache-in-litellm)
- [62: How do you turn on Redis caching in the SDK?](#62-how-do-you-turn-on-redis-caching-in-the-sdk)
- [63: How do you turn on caching in the proxy?](#63-how-do-you-turn-on-caching-in-the-proxy)
- [64: Why might a cache hit return a stale answer?](#64-why-might-a-cache-hit-return-a-stale-answer)
- [65: How do you make cache hits more likely?](#65-how-do-you-make-cache-hits-more-likely)
- [66: What is a success callback?](#66-what-is-a-success-callback)
- [67: How do you enable a built-in logging integration in the proxy?](#67-how-do-you-enable-a-built-in-logging-integration-in-the-proxy)
- [68: How do you write a custom callback in Python?](#68-how-do-you-write-a-custom-callback-in-python)
- [69: What is async_log_failure_event used for?](#69-what-is-async_log_failure_event-used-for)
- [70: What is the difference between a callback and a guardrail?](#70-what-is-the-difference-between-a-callback-and-a-guardrail)
- [71: How do you track cost of each request?](#71-how-do-you-track-cost-of-each-request)
- [72: Where does LiteLLM get model prices from?](#72-where-does-litellm-get-model-prices-from)
- [73: How do you set a budget on a team?](#73-how-do-you-set-a-budget-on-a-team)
- [74: What happens when a budget is exceeded?](#74-what-happens-when-a-budget-is-exceeded)
- [75: What is the difference between a soft budget and a hard budget?](#75-what-is-the-difference-between-a-soft-budget-and-a-hard-budget)
- [76: How do guardrails work in the proxy?](#76-how-do-guardrails-work-in-the-proxy)
- [77: What are the common guardrail modes?](#77-what-are-the-common-guardrail-modes)
- [78: How do you attach a guardrail to a key?](#78-how-do-you-attach-a-guardrail-to-a-key)
- [79: What does the PII masking guardrail do?](#79-what-does-the-pii-masking-guardrail-do)
- [80: What are the main ways to send a request with a model alias that spans providers?](#80-what-are-the-main-ways-to-send-a-request-with-a-model-alias-that-spans-providers)
- [81: How do you set up a fallback between two providers?](#81-how-do-you-set-up-a-fallback-between-two-providers)
- [82: What happens when all deployments in a group are in cooldown?](#82-what-happens-when-all-deployments-in-a-group-are-in-cooldown)
- [83: What is the difference between Router.completion and the proxy's /chat/completions?](#83-what-is-the-difference-between-routercompletion-and-the-proxys-chatcompletions)
- [84: How do you pass a request timeout from a client?](#84-how-do-you-pass-a-request-timeout-from-a-client)
- [85: Why should you avoid retrying at both the client and the proxy?](#85-why-should-you-avoid-retrying-at-both-the-client-and-the-proxy)
- [86: How do you run the proxy with multiple workers?](#86-how-do-you-run-the-proxy-with-multiple-workers)
- [87: Why does the proxy need a database?](#87-why-does-the-proxy-need-a-database)
- [88: How do you turn on verbose debug logging?](#88-how-do-you-turn-on-verbose-debug-logging)
- [89: How do you handle a provider that does not support a parameter?](#89-how-do-you-handle-a-provider-that-does-not-support-a-parameter)
- [90: What is prompt caching and how does LiteLLM relate to it?](#90-what-is-prompt-caching-and-how-does-litellm-relate-to-it)
- [91: How do you compare cost across providers for one prompt?](#91-how-do-you-compare-cost-across-providers-for-one-prompt)
- [92: What is the Auto Router?](#92-what-is-the-auto-router)
- [93: How do you expose an embeddings model through the proxy?](#93-how-do-you-expose-an-embeddings-model-through-the-proxy)
- [94: How do you expose image generation through the proxy?](#94-how-do-you-expose-image-generation-through-the-proxy)
- [95: What is pass-through routing?](#95-what-is-pass-through-routing)
- [96: How do you test a LiteLLM config before deploying it?](#96-how-do-you-test-a-litellm-config-before-deploying-it)
- [97: What is the difference between model and model_name in an OpenAI client request?](#97-what-is-the-difference-between-model-and-model_name-in-an-openai-client-request)
- [98: How do you rotate a virtual key?](#98-how-do-you-rotate-a-virtual-key)
- [99: How do you revoke a virtual key?](#99-how-do-you-revoke-a-virtual-key)
- [100: How does LiteLLM help with vendor lock-in?](#100-how-does-litellm-help-with-vendor-lock-in)

### Advanced Questions (101-150)

- [101: How does LiteLLM translate one request format to many providers?](#101-how-does-litellm-translate-one-request-format-to-many-providers)
- [102: How is the proxy request path structured?](#102-how-is-the-proxy-request-path-structured)
- [103: Where does the spend write happen, and why is it asynchronous?](#103-where-does-the-spend-write-happen-and-why-is-it-asynchronous)
- [104: How do you scale the proxy horizontally?](#104-how-do-you-scale-the-proxy-horizontally)
- [105: Why does rate limiting need Redis in a multi-replica setup?](#105-why-does-rate-limiting-need-redis-in-a-multi-replica-setup)
- [106: How does the router track deployment health?](#106-how-does-the-router-track-deployment-health)
- [107: What is a cooldown window and how is it chosen?](#107-what-is-a-cooldown-window-and-how-is-it-chosen)
- [108: How would you design fallbacks for a multi-region provider outage?](#108-how-would-you-design-fallbacks-for-a-multi-region-provider-outage)
- [109: What are the security risks of the master key?](#109-what-are-the-security-risks-of-the-master-key)
- [110: How do virtual keys protect the real provider keys?](#110-how-do-virtual-keys-protect-the-real-provider-keys)
- [111: How do you restrict a key to some models?](#111-how-do-you-restrict-a-key-to-some-models)
- [112: How would you isolate spend for a multi-tenant SaaS?](#112-how-would-you-isolate-spend-for-a-multi-tenant-saas)
- [113: What is the difference between a budget on a key and a budget on a team?](#113-what-is-the-difference-between-a-budget-on-a-key-and-a-budget-on-a-team)
- [114: How do you prevent prompt injection from reaching a provider?](#114-how-do-you-prevent-prompt-injection-from-reaching-a-provider)
- [115: How do you keep prompts out of logs for privacy?](#115-how-do-you-keep-prompts-out-of-logs-for-privacy)
- [116: How does the proxy handle streaming for latency?](#116-how-does-the-proxy-handle-streaming-for-latency)
- [117: What is the cost of a fallback in latency?](#117-what-is-the-cost-of-a-fallback-in-latency)
- [118: How would you add a custom provider to LiteLLM?](#118-how-would-you-add-a-custom-provider-to-litellm)
- [119: How do you test a custom callback without calling a real provider?](#119-how-do-you-test-a-custom-callback-without-calling-a-real-provider)
- [120: What are the main failure modes of a proxy deployment?](#120-what-are-the-main-failure-modes-of-a-proxy-deployment)
- [121: How do you roll out a config change safely?](#121-how-do-you-roll-out-a-config-change-safely)
- [122: How do you monitor LiteLLM in production?](#122-how-do-you-monitor-litellm-in-production)
- [123: What does the num_retries value cost when a provider has an outage?](#123-what-does-the-num_retries-value-cost-when-a-provider-has-an-outage)
- [124: How do you avoid a thundering herd after a cooldown ends?](#124-how-do-you-avoid-a-thundering-herd-after-a-cooldown-ends)
- [125: How would you size the number of proxy workers?](#125-how-would-you-size-the-number-of-proxy-workers)
- [126: What is the role of the database connection pool?](#126-what-is-the-role-of-the-database-connection-pool)
- [127: How do you handle a database migration for the proxy?](#127-how-do-you-handle-a-database-migration-for-the-proxy)
- [128: How would you handle a sudden spike in spend on one key?](#128-how-would-you-handle-a-sudden-spike-in-spend-on-one-key)
- [129: How do you implement per-user budgets for an end-user app?](#129-how-do-you-implement-per-user-budgets-for-an-end-user-app)
- [130: What is the trade-off of one shared key versus many keys?](#130-what-is-the-trade-off-of-one-shared-key-versus-many-keys)
- [131: How does LiteLLM handle tool calling across providers?](#131-how-does-litellm-handle-tool-calling-across-providers)
- [132: How do you test that all providers in a group return a compatible tool call?](#132-how-do-you-test-that-all-providers-in-a-group-return-a-compatible-tool-call)
- [133: How would you add structured output to a model that does not support JSON mode?](#133-how-would-you-add-structured-output-to-a-model-that-does-not-support-json-mode)
- [134: What is the risk of the drop_params setting in production?](#134-what-is-the-risk-of-the-drop_params-setting-in-production)
- [135: How do you avoid vendor-specific bugs in a fallback chain?](#135-how-do-you-avoid-vendor-specific-bugs-in-a-fallback-chain)
- [136: How does LiteLLM handle provider API version changes?](#136-how-does-litellm-handle-provider-api-version-changes)
- [137: How do you pin a LiteLLM version in Docker?](#137-how-do-you-pin-a-litellm-version-in-docker)
- [138: What does the Node.js client need to handle streaming errors?](#138-what-does-the-nodejs-client-need-to-handle-streaming-errors)
- [139: How do you handle a 429 from the proxy in Node.js?](#139-how-do-you-handle-a-429-from-the-proxy-in-nodejs)
- [140: How do you test budget enforcement end to end?](#140-how-do-you-test-budget-enforcement-end-to-end)
- [141: What is the role of the master key in key generation with the API?](#141-what-is-the-role-of-the-master-key-in-key-generation-with-the-api)
- [142: How would you build an internal AI gateway for many teams?](#142-how-would-you-build-an-internal-ai-gateway-for-many-teams)
- [143: How do you migrate an app from direct OpenAI calls to the proxy?](#143-how-do-you-migrate-an-app-from-direct-openai-calls-to-the-proxy)
- [144: What is the trade-off of routing everything through a proxy?](#144-what-is-the-trade-off-of-routing-everything-through-a-proxy)
- [145: How do you handle very long prompts across models with different context sizes?](#145-how-do-you-handle-very-long-prompts-across-models-with-different-context-sizes)
- [146: How would you debug a request that returns a wrong model in the logs?](#146-how-would-you-debug-a-request-that-returns-a-wrong-model-in-the-logs)
- [147: What is the difference between the SDK and the proxy for cost tracking?](#147-what-is-the-difference-between-the-sdk-and-the-proxy-for-cost-tracking)
- [148: How does LiteLLM handle embeddings batch size limits?](#148-how-does-litellm-handle-embeddings-batch-size-limits)
- [149: How would you evaluate whether a model switch is safe?](#149-how-would-you-evaluate-whether-a-model-switch-is-safe)
- [150: What would you check before going to production with LiteLLM?](#150-what-would-you-check-before-going-to-production-with-litellm)

---

# Easy Questions (1-50)

## 1: What is LiteLLM?

LiteLLM is an open-source project with two parts. The Python SDK lets you call many LLM providers with one function signature, and the LiteLLM Proxy is a server that exposes an OpenAI-compatible HTTP API in front of those providers. Teams use it to avoid writing a separate client for each provider.

## 2: What problem does LiteLLM solve?

Every LLM provider has its own SDK, request format, error types and model names. LiteLLM translates your request into each provider's format and maps the response back to the OpenAI format. You can switch from one provider to another by changing the model string, not your application code.

## 3: How do you install LiteLLM for Python?

Install it with pip. The proxy extras add the server dependencies.

```bash
pip install litellm
pip install 'litellm[proxy]'
```

The first command installs the SDK. The second adds the proxy server and its dependencies.

## 4: How do you make a basic chat completion call with the SDK?

Import `completion` and pass a provider-prefixed model name, plus the messages. The provider API key is read from an environment variable.

```python
import os
from litellm import completion

os.environ["OPENAI_API_KEY"] = "sk-..."

response = completion(
    model="openai/gpt-4o-mini",
    messages=[{"role": "user", "content": "Say hello in one sentence."}],
)
print(response.choices[0].message.content)
```

## 5: What does the provider prefix in a model name mean?

The prefix tells LiteLLM which provider to call. `openai/gpt-4o-mini` goes to OpenAI, and `anthropic/<model>` goes to Anthropic. Without a prefix, LiteLLM tries to guess the provider from the model name, which can be ambiguous, so the prefix is the safer choice.

## 6: What is the response format of completion?

LiteLLM returns an object that follows the OpenAI chat completion shape. You read the text from `response.choices[0].message.content`, and token counts from `response.usage`. Because the shape is the same across providers, your parsing code does not change.

## 7: What is the difference between completion and acompletion?

`completion` is a synchronous call that blocks until the provider responds. `acompletion` is the async version and must be awaited. Use `acompletion` in async web servers so one slow request does not block other requests.

```python
import asyncio
from litellm import acompletion

async def main():
    response = await acompletion(
        model="openai/gpt-4o-mini",
        messages=[{"role": "user", "content": "Hi"}],
    )
    print(response.choices[0].message.content)

asyncio.run(main())
```

## 8: How do you stream a response with LiteLLM?

Pass `stream=True` and iterate over the chunks. Each chunk follows the OpenAI streaming delta format.

```python
from litellm import completion

stream = completion(
    model="openai/gpt-4o-mini",
    messages=[{"role": "user", "content": "Count to five."}],
    stream=True,
)
for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="")
```

## 9: What is an embedding call in LiteLLM?

LiteLLM exposes `embedding` for embedding models, with the same provider-prefixed model naming. It returns the vectors in the OpenAI embeddings response format.

```python
from litellm import embedding

response = embedding(
    model="openai/text-embedding-3-small",
    input=["LiteLLM routes requests."],
)
print(len(response.data[0]["embedding"]))
```

## 10: What is the LiteLLM Proxy?

The proxy is a standalone HTTP server, started with the `litellm` command. It serves an OpenAI-compatible API, so any OpenAI client can call it. It also adds features the SDK alone does not have: virtual keys, budgets, rate limits, a model dashboard and a shared config file.

## 11: How do you start the proxy with a config file?

Run the `litellm` command with the `--config` flag. By default it listens on port 4000.

```bash
litellm --config config.yaml
```

## 12: What does a minimal proxy config.yaml look like?

The file has a `model_list` with one entry per model you want to expose. Each entry has a `model_name` that clients use, and `litellm_params` that describe the real provider model.

```yaml
model_list:
  - model_name: fast-chat
    litellm_params:
      model: openai/gpt-4o-mini
      api_key: os.environ/OPENAI_API_KEY
```

## 13: What does os.environ/ mean in the YAML config?

The `os.environ/` prefix tells the proxy to read the value from an environment variable at startup. The secret stays out of the config file. For example, `api_key: os.environ/OPENAI_API_KEY` reads the `OPENAI_API_KEY` variable.

## 14: What is the difference between model_name and litellm_params.model?

`model_name` is the public name your application sends in each request. `litellm_params.model` is the real provider model that LiteLLM calls behind it. Renaming the provider model does not change client code, because clients only know the public name.

## 15: How do you call the proxy from Node.js with the openai package?

Create an OpenAI client that points at the proxy base URL and uses a LiteLLM key. Then call the chat completions endpoint with a `model` value that matches a `model_name` in the config.

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "http://localhost:4000",
  apiKey: process.env.LITELLM_KEY,
});

const response = await client.chat.completions.create({
  model: "fast-chat",
  messages: [{ role: "user", content: "Say hello in one sentence." }],
});

console.log(response.choices[0].message.content);
```

## 16: Why does the Node.js client use the openai package for LiteLLM?

LiteLLM copies the OpenAI API surface, so the official `openai` package works without changes. You only change `baseURL` and `apiKey`. Your code then works with any model LiteLLM serves, not just OpenAI models.

## 17: What is a master key in the proxy?

The master key is an admin secret set in `general_settings`. It can create virtual keys, read spend and manage teams. Clients should never receive it. Use it only for admin scripts and the key management API.

```yaml
general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

## 18: What is a virtual key?

A virtual key is a key that LiteLLM issues. It looks like `sk-...`, but it maps to rules you set, such as allowed models, a budget, and rate limits. You give one to each app, user or team instead of the real provider key.

## 19: How do you create a virtual key?

Call the `/key/generate` endpoint with the master key. The response contains the new key. This is a sketch of the request with a model allow list and a budget.

```javascript
const res = await fetch("http://localhost:4000/key/generate", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.LITELLM_MASTER_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    models: ["fast-chat"],
    max_budget: 10,
    budget_duration: "30d",
  }),
});

const { key } = await res.json();
console.log(key);
```

## 20: What is the /v1/models endpoint used for?

It lists the model names the caller is allowed to use. Clients and tools call it to discover models. The list respects the permissions of the key that makes the request.

## 21: What is the difference between a model group and a deployment?

A model group is all the entries that share one `model_name`. Each entry in the group is a deployment, which is one provider model with its own credentials. When a client asks for `fast-chat`, the router picks one of the deployments in that group.

## 22: How do you check that the proxy is running?

Call the health endpoints. `/health/liveliness` returns a simple success response when the process is alive. `/health/readiness` also checks the database and other dependencies. Load balancers and Kubernetes probes use these routes.

## 23: What is the drop_params setting?

Some providers reject parameters they do not support. Setting `drop_params: true` under `litellm_settings` tells LiteLLM to remove those parameters before the call instead of failing.

```yaml
litellm_settings:
  drop_params: true
```

## 24: What are the two main ways to deploy the proxy?

You can run it as a Python process with `pip install 'litellm[proxy]'` and the `litellm` command, or run the official Docker image. In production, the Docker image is more common because it bundles the dependencies and keeps the runtime consistent.

## 25: What does the litellm_settings block control?

It holds library-wide settings for the proxy, such as `drop_params`, `success_callback` and `failure_callback`, the cache, and logging. Values here apply to every model in the config, unlike `router_settings`, which controls routing behavior and retries.

## 26: What is a model alias in the proxy config?

An alias lets you map one public name to another. You can use `router_settings` with `model_group_alias` to point an old name at a new group, so clients keep working after you change models. The client still sends the old name, and the proxy sends the request to the new group.

## 27: What is the LiteLLM Admin UI?

The proxy serves a web dashboard, usually at `/ui`. You can create keys, teams and users there, view spend and logs, and check model health. It is useful for admins, while automated tasks should use the API.

## 28: How do you send request metadata to LiteLLM?

Add a `metadata` object to the request body. LiteLLM stores the metadata with the request log, so you can filter spend by tags or user later. Many teams attach a team name or a feature name this way.

```javascript
const response = await client.chat.completions.create({
  model: "fast-chat",
  messages: [{ role: "user", content: "Summarize this ticket." }],
  user: "customer-4821",
  metadata: { feature: "ticket-summary" },
});
```

The `openai` package sends unknown body fields as is, so `metadata` reaches the proxy.

## 29: What does the user field do in a LiteLLM request?

The `user` field is part of the OpenAI API. LiteLLM passes it on to the provider where supported and uses it in logs and spend reports. It helps you attribute cost to one end user.

## 30: What is a team in LiteLLM?

A team is a group of users that share keys, budgets and model access. You create a team with the `/team/new` endpoint. A key can belong to a team, and team limits apply to every key in it.

## 31: What is a user in LiteLLM?

A user is an identity inside LiteLLM, such as a developer or an end customer. Users can belong to teams and can own keys. Budgets can be set on users as well as keys and teams.

## 32: What does max_budget do on a key?

`max_budget` is the spend limit in US dollars for that key. When the key's recorded spend reaches the limit, LiteLLM rejects new requests from it. Set `budget_duration` (for example `30d`) to reset the spend on a schedule.

## 33: What is rpm_limit and tpm_limit?

`rpm_limit` caps requests per minute, and `tpm_limit` caps tokens per minute. You can set them on a key, team or user. When the limit is hit, the proxy returns an error with status 429 until the window resets.

## 34: Where can you set rate limits on a model?

You can set `rpm` and `tpm` inside a deployment's `litellm_params`. These limits apply to that deployment, so the router skips it when it is at its limit and sends traffic to other deployments in the group.

```yaml
model_list:
  - model_name: fast-chat
    litellm_params:
      model: openai/gpt-4o-mini
      api_key: os.environ/OPENAI_API_KEY
      rpm: 500
      tpm: 200000
```

## 35: What is the difference between a key limit and a deployment limit?

A key limit belongs to a caller. It stops one app or user from using too much. A deployment limit belongs to the provider account. It keeps the proxy under the quota the provider gave you. You usually need both.

## 36: What is a fallback in LiteLLM?

A fallback is a backup model group. If a request to the main group fails after retries, LiteLLM sends it to the fallback group. The client gets an answer from the backup and does not see the failure.

## 37: How do you configure a fallback in the proxy?

Put a `fallbacks` list under `router_settings`. Each item maps a model group to a list of backup groups. Both groups must exist in `model_list`.

```yaml
router_settings:
  num_retries: 2
  fallbacks:
    - fast-chat: ["backup-chat"]
```

## 38: What is a retry in LiteLLM and when does it happen?

A retry sends the same request again to a deployment after a transient error. Typical retryable errors are timeouts, rate limit responses and server errors from the provider. Errors such as a bad API key or an invalid request are not retried, because repeating them will fail again.

## 39: How do you set the number of retries?

Use `num_retries` in `router_settings` for the proxy, or as a parameter when you create the SDK `Router`. The value is the number of extra attempts after the first call fails.

## 40: What is a timeout in the LiteLLM config?

A timeout is the number of seconds to wait for a provider response before giving up. Set it in `litellm_params` for a deployment, or as a global default in `router_settings`. Timeouts matter because a hung provider can otherwise block a worker for minutes.

## 41: What is the LiteLLM Router class?

`Router` is the SDK class that manages a list of deployments. It picks one deployment for each call, handles retries, fallbacks and cooldowns, and tracks errors. The proxy uses the same router internally.

```python
import os
from litellm import Router

router = Router(
    model_list=[
        {
            "model_name": "fast-chat",
            "litellm_params": {
                "model": "openai/gpt-4o-mini",
                "api_key": os.environ["OPENAI_API_KEY"],
            },
        }
    ],
)

response = router.completion(
    model="fast-chat",
    messages=[{"role": "user", "content": "Hello"}],
)
```

## 42: How do you call a Router asynchronously?

Use `router.acompletion` with `await`. The method takes the same arguments as `router.completion`, and it runs the same retry and fallback logic.

## 43: What does the model_list argument of Router contain?

It is a list of dictionaries, each with a `model_name` and `litellm_params`. This is the same structure as `model_list` in the proxy config. Two or more entries with the same `model_name` form a load-balanced group.

## 44: How does the Router choose between deployments in a group?

The router uses the `routing_strategy` you set. The default is `simple-shuffle`, which picks a deployment at random, weighted by its settings. Other strategies pick by lowest latency, least busy deployment, or usage, depending on the option.

## 45: What is simple-shuffle routing?

`simple-shuffle` is the default routing strategy. It spreads requests across the healthy deployments in a group, with weights you can set. It does not look at latency or load, so it is simple and predictable.

## 46: What is a weight on a deployment?

A weight sets how often the router picks a deployment compared to the others in the same group. You can give a larger provider account a bigger share of traffic. Weights are set in the deployment's `litellm_params` or `model_info`, depending on the version.

## 47: What does allowed_fails do?

`allowed_fails` is the number of failures a deployment can have in a short window before the router puts it in cooldown. Once a deployment is in cooldown, the router stops sending traffic to it for a while.

## 48: What is a cooldown?

A cooldown is a temporary removal of a failing deployment from the rotation. The router skips it until the cooldown period ends, then tries it again. This stops one broken provider account from slowing every request.

## 49: How do you handle an error from LiteLLM in Python?

LiteLLM maps provider errors to OpenAI-style exception classes. You catch them with the same names you would use for the OpenAI SDK, such as `RateLimitError` and `Timeout`. The exception classes are importable from `litellm`.

```python
import litellm
from litellm import completion

try:
    completion(
        model="openai/gpt-4o-mini",
        messages=[{"role": "user", "content": "Hi"}],
    )
except litellm.RateLimitError as err:
    print("Rate limited, try again later:", err)
except litellm.Timeout as err:
    print("The provider timed out:", err)
```

## 50: What is the difference between an SDK fallback and a proxy fallback?

An SDK fallback is set in code, in the `Router` object of one process. A proxy fallback is set in `config.yaml` and applies to every client that calls the proxy. Proxy fallbacks are easier to change without a deploy of the app.

# Moderate Questions (51-100)

## 51: How do you configure load balancing across two OpenAI keys in the proxy?

Add two entries with the same `model_name` and different API keys. The proxy treats them as one group and spreads traffic across both.

```yaml
model_list:
  - model_name: fast-chat
    litellm_params:
      model: openai/gpt-4o-mini
      api_key: os.environ/OPENAI_KEY_A
  - model_name: fast-chat
    litellm_params:
      model: openai/gpt-4o-mini
      api_key: os.environ/OPENAI_KEY_B
```

Clients keep sending `fast-chat`, and they never see which key served the request.

## 52: How does latency-based-routing work?

The router records how long each deployment takes to respond and sends new requests to the fastest ones. It averages recent timings, so a slow provider gets less traffic over time. You enable it with `routing_strategy` in `router_settings`.

```yaml
router_settings:
  routing_strategy: latency-based-routing
```

## 53: What is least-busy routing?

`least-busy` sends each request to the deployment with the fewest requests in progress. It fits long streaming responses, where request count matters more than latency. The router tracks in-flight calls in memory.

## 54: What is usage-based-routing?

This strategy sends requests to the deployment with the lowest token usage in the current window. It helps keep several provider accounts under their own quotas. Compare it with `simple-shuffle` when your accounts have different rate limits.

## 55: What is a cost-based routing strategy?

Cost-based routing prefers the cheapest deployment in a group, using prices from LiteLLM's model cost map. It is useful when several providers serve the same model. Check the docs for the exact option name in your version, since the routing options have been renamed in past releases.

## 56: How do you pick a routing strategy for a real workload?

Start with `simple-shuffle` for predictable spread. Move to latency-based routing if providers differ in speed, and use least-busy for long streams. Measure p95 latency and error rate after each change, because the best choice depends on your traffic and providers.

## 57: What is the difference between retries and fallbacks?

Retries call the same deployment group again, hoping the error was temporary. Fallbacks move the request to a different model group after retries fail. Use retries for brief provider hiccups and fallbacks for a provider that is down.

## 58: What are context_window_fallbacks?

These fallbacks send a request to a larger-context model when the prompt is too long for the first model. The first model returns a context length error, and LiteLLM retries on the bigger model. This avoids failing on long documents.

```yaml
router_settings:
  context_window_fallbacks:
    - fast-chat: ["long-context-chat"]
```

## 59: What are content_policy_fallbacks?

These fallbacks send a request to a different model group when the first provider blocks the content with a policy error. Use them with care, because switching providers to get around a block may break your own policy rules.

## 60: How do you add a per-error retry policy?

Newer LiteLLM versions let you set retry counts per error type, for example more retries for rate limits than for bad requests. A policy value for an error kind replaces the global `num_retries` for that kind. Check the retry policy section of the reliability docs for the exact keys in your version.

## 61: What is the cache in LiteLLM?

The cache stores responses to identical requests, so a repeat call returns the saved answer without calling the provider. It saves money and latency. LiteLLM supports several backends, including in-memory, Redis, and disk.

## 62: How do you turn on Redis caching in the SDK?

Create a `Cache` object with type `redis` and assign it to `litellm.cache`. The cache is then used for every call that follows.

```python
import litellm
from litellm.caching import Cache

litellm.cache = Cache(
    type="redis",
    host="localhost",
    port=6379,
    password="",
)
```

Check the cache docs for the exact keyword names in your version before deploying.

## 63: How do you turn on caching in the proxy?

Set `cache: true` under `litellm_settings` and give the backend under `cache_params`. Redis is the common choice when several proxy instances share one cache.

```yaml
litellm_settings:
  cache: true
  cache_params:
    type: redis
    host: os.environ/REDIS_HOST
    port: os.environ/REDIS_PORT
    password: os.environ/REDIS_PASSWORD
```

## 64: Why might a cache hit return a stale answer?

A cache only matches identical requests, but it cannot see changes in the world. If the model's answer depends on current data, a cached reply may be out of date. Set a TTL on the cache, or skip caching for requests that depend on live data.

## 65: How do you make cache hits more likely?

A cache matches the whole request, so the same model, messages and parameters must match exactly. A timestamp or request ID inside the prompt makes every request unique and kills cache hits. Keep prompt templates fixed and put dynamic values at the end of the messages.

## 66: What is a success callback?

A success callback is code that runs after a successful LLM call. It gets the request, the response, the start and end times, and the cost. Teams use success callbacks to send logs to observability tools.

## 67: How do you enable a built-in logging integration in the proxy?

List the integration name under `success_callback` in `litellm_settings`. The integration needs its own keys, usually as environment variables. Names such as `langfuse` and `prometheus` are supported, depending on the version.

```yaml
litellm_settings:
  success_callback: ["langfuse"]
  failure_callback: ["langfuse"]
```

## 68: How do you write a custom callback in Python?

Subclass `CustomLogger` and override the async success or failure hook. Register your object in `litellm.callbacks`. The hook receives `kwargs`, the `response_obj`, and the start and end times.

```python
import litellm
from litellm.integrations.custom_logger import CustomLogger

class TimingLogger(CustomLogger):
    async def async_log_success_event(self, kwargs, response_obj, start_time, end_time):
        seconds = (end_time - start_time).total_seconds()
        print(f"Model {kwargs['model']} took {seconds:.2f}s")

litellm.callbacks = [TimingLogger()]
```

## 69: What is async_log_failure_event used for?

It runs when a call fails. You use it to record the error type, the model, and the deployment that failed. This data helps you spot a provider that is failing more often than normal.

## 70: What is the difference between a callback and a guardrail?

A callback observes a request and never changes it. A guardrail can block, change or flag the request or response. Guardrails run inside the request path, while callbacks usually run after it finishes.

## 71: How do you track cost of each request?

LiteLLM computes the cost of each call from its price table. In the SDK, call `litellm.completion_cost` with the response, or read the cost from the response's hidden params. In the proxy, cost is saved with each request log and rolled up per key, team and user.

```python
from litellm import completion, completion_cost

response = completion(
    model="openai/gpt-4o-mini",
    messages=[{"role": "user", "content": "Hi"}],
)
print(completion_cost(completion_response=response))
```

## 72: Where does LiteLLM get model prices from?

It ships a price map, `litellm.model_cost`, that lists the input and output price per token for each model. You can update the map from a file or a URL, which helps when a provider changes its prices. Prices in the map are used for spend and budget checks.

## 73: How do you set a budget on a team?

Call `/team/new` with a `max_budget` and a `budget_duration`. Every key and user in that team then counts against the shared budget. This is the usual way to control spend for a department.

```javascript
await fetch("http://localhost:4000/team/new", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.LITELLM_MASTER_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    team_alias: "support-bot",
    max_budget: 200,
    budget_duration: "30d",
  }),
});
```

## 74: What happens when a budget is exceeded?

The proxy rejects new requests from that key, user or team with an error. Requests already in progress usually finish. The spend resets when the budget duration starts again, or you can raise the limit manually.

## 75: What is the difference between a soft budget and a hard budget?

A hard budget blocks calls once it is reached. A soft budget only sends an alert, so the traffic keeps flowing. Use soft budgets to warn owners before a limit, and hard budgets as the final safety stop.

## 76: How do guardrails work in the proxy?

A guardrail is a check that runs around each request. You define it under `guardrails` in the config, then pick when it runs: before the provider call, after it, or during the call. Guardrails can block a request or mask data in it.

```yaml
guardrails:
  - guardrail_name: pii-mask
    litellm_params:
      guardrail: presidio
      mode: pre_call
```

## 77: What are the common guardrail modes?

`pre_call` runs before the request reaches the provider, so it can block or mask input. `post_call` runs on the response before the client sees it. `during_call` runs in parallel with the provider call, which keeps latency low but cannot stop the call once it has started.

## 78: How do you attach a guardrail to a key?

Name the guardrails in the key's settings when you create it, or in a team's settings. Then every request made with that key goes through those checks. This lets you apply strict checks to one customer and looser checks to another.

## 79: What does the PII masking guardrail do?

It finds personal data such as names, emails and phone numbers in the prompt, and replaces them with placeholders before the provider sees them. Many teams use Microsoft Presidio for this. The masked values can be restored in the response if the guardrail supports it.

## 80: What are the main ways to send a request with a model alias that spans providers?

You define one `model_name` with several deployments from different providers. The router then sends traffic to any of them, and the client never changes its code. This is a common way to hedge against a single provider outage.

## 81: How do you set up a fallback between two providers?

Create one group for each provider, then list the first group as the primary in `fallbacks`. Make sure each provider has its own key and that the models are close in capability. Test the fallback by setting a bad key on the primary.

## 82: What happens when all deployments in a group are in cooldown?

The router has no healthy deployment to pick, so the request fails, or it moves to the fallback group if you set one. Many teams set a fallback so a total outage of one group still returns an answer.

## 83: What is the difference between Router.completion and the proxy's /chat/completions?

`Router.completion` runs inside your Python process and uses its own in-memory state. The proxy endpoint `/chat/completions` runs the same router logic in a shared server. Use the proxy when many services need the same routing and budget rules.

## 84: How do you pass a request timeout from a client?

Most OpenAI clients accept a timeout option. The `openai` package for Node.js takes `timeout` in milliseconds when you create the client, and the proxy applies its own timeout on the provider call. Set both, and make the client timeout longer than the proxy timeout so the client gets a clean error.

```javascript
const client = new OpenAI({
  baseURL: "http://localhost:4000",
  apiKey: process.env.LITELLM_KEY,
  timeout: 60_000,
  maxRetries: 0,
});
```

Setting `maxRetries: 0` on the client stops double retries, because the proxy already retries.

## 85: Why should you avoid retrying at both the client and the proxy?

Each layer retries on failure, so the number of attempts multiplies. Three client retries times three proxy retries can mean nine calls to a failing provider, and a longer wait for the user. Pick one layer to retry, usually the proxy, since it knows the provider state.

## 86: How do you run the proxy with multiple workers?

Start the proxy with the `--num_workers` flag, or run several containers behind a load balancer. Each worker keeps its own in-memory router state, so use a shared database and Redis for keys, spend and cache. Rate limit counters shared across workers need Redis.

## 87: Why does the proxy need a database?

The database stores virtual keys, teams, users, spend logs and the config of models added through the UI. Without it, the proxy can still serve requests from the YAML file, but it cannot issue keys or track spend. PostgreSQL is the usual choice.

```yaml
general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/DATABASE_URL
```

## 88: How do you turn on verbose debug logging?

Set the `LITELLM_LOG` environment variable to `DEBUG`. Debug logs show the request sent to each provider and the response. Turn them off in production, because the logs can include prompt content.

## 89: How do you handle a provider that does not support a parameter?

Use `drop_params` to remove unsupported fields, or check the provider's support list. For a model that needs a fixed value, such as temperature 1, you can map the parameter in the config. Dropping silently can change behavior, so log which fields were removed during testing.

## 90: What is prompt caching and how does LiteLLM relate to it?

Prompt caching is a feature of some providers that reuses the processed prefix of a prompt. It lowers cost and latency for repeated long prompts. LiteLLM passes the cache markers through to providers that support them, and it reports the cached token counts in the usage object.

## 91: How do you compare cost across providers for one prompt?

Send the same prompt to each deployment, then read `completion_cost` from each response. The costs use the same price map, so the numbers are comparable. Include latency and quality, since the cheapest model is not always the best fit.

## 92: What is the Auto Router?

The Auto Router is a routing mode that chooses a model for each request based on rules or on the request content, such as its complexity. It lets a single model name serve both cheap and hard requests. Check the release notes of your version, because the feature has changed across recent releases.

## 93: How do you expose an embeddings model through the proxy?

Add an entry with `litellm_params.model` set to the embedding model, such as `openai/text-embedding-3-small`. Clients call `/embeddings` with the public name. This keeps embedding traffic under the same keys, budgets and logs as chat.

## 94: How do you expose image generation through the proxy?

Add a model entry for the image model, then call `/images/generations` with the same OpenAI shape. The proxy converts the request for each provider. The same keys and budgets apply to image calls.

## 95: What is pass-through routing?

Pass-through routes send a request to a provider endpoint without changing its format. They are useful for features the OpenAI format does not cover, such as a provider's native file APIs. You still get authentication and logging through the proxy.

## 96: How do you test a LiteLLM config before deploying it?

Run the proxy locally with the same config and send a request for each `model_name` with the Node.js client. Then stop one provider key and check that fallbacks and cooldowns work. Add these checks to CI so config changes fail early.

## 97: What is the difference between model and model_name in an OpenAI client request?

The `model` field in the request must match a `model_name` the proxy knows. It does not match the provider's model name. A request with a provider model name and no matching `model_name` returns a model not found error.

## 98: How do you rotate a virtual key?

Create a new key with the same limits, give it to the app, then revoke the old one. Newer versions can rotate keys on a schedule, which avoids long-lived secrets. Keep the old key valid for a short grace period so deploys do not fail mid-rollout.

## 99: How do you revoke a virtual key?

Call the key delete endpoint with the master key and the key to remove. Requests with that key fail right away. Use this when a key leaks or an app is retired.

## 100: How does LiteLLM help with vendor lock-in?

Your app talks to one OpenAI-compatible API, and the provider is set in the config. Switching from one provider to another is a config change plus a test run. Because the API surface is the OpenAI one, the client code does not need a rewrite.

# Advanced Questions (101-150)

## 101: How does LiteLLM translate one request format to many providers?

Each provider has an adapter that maps the OpenAI request to that provider's API. It converts messages, tool definitions, and parameters, then maps the provider response back to the OpenAI shape. Unsupported parameters either fail or are dropped, based on `drop_params`.

## 102: How is the proxy request path structured?

A request hits the FastAPI server, which authenticates the key and checks budgets and rate limits. Then the router picks a deployment and calls the provider adapter. Callbacks run on success or failure, and spend is written to the database asynchronously so the response is not held up.

## 103: Where does the spend write happen, and why is it asynchronous?

Spend and log rows are queued and written in batches, so a slow database does not add latency to each response. The trade-off is that spend totals can lag a few seconds behind. Budget checks may allow a small overshoot during that window.

## 104: How do you scale the proxy horizontally?

Run several stateless proxy replicas behind a load balancer. Store keys, spend and config in PostgreSQL and rate limit counters and cache in Redis, so every replica sees the same state. Keep the router config identical across replicas.

## 105: Why does rate limiting need Redis in a multi-replica setup?

Each replica that counts requests in memory sees only its share of traffic. A key with a 100 rpm limit could get 100 requests per replica. Redis holds one shared counter, so the limit holds across the whole fleet.

## 106: How does the router track deployment health?

The router records successes, failures and latency per deployment in memory. It uses those numbers for cooldowns and for the routing strategy. Because the state is in memory, each proxy replica learns health on its own, which is fine for most traffic patterns.

## 107: What is a cooldown window and how is it chosen?

A cooldown window is the period a failing deployment is excluded. A short window recovers fast but may send traffic to a sick provider again too soon. A long window protects the fleet but wastes capacity. Tune `cooldown_time` based on how fast the provider usually recovers.

## 108: How would you design fallbacks for a multi-region provider outage?

Create deployments in two regions for the same model group, so the router balances across them. Add a fallback group on a different provider for the case where the whole provider is down. Test each layer by blocking one region, then the whole provider.

## 109: What are the security risks of the master key?

Anyone with the master key can create keys, read spend and change config. Store it in a secrets manager, rotate it when staff change, and never ship it to a browser or mobile app. Give admin scripts their own short-lived keys when you can.

## 110: How do virtual keys protect the real provider keys?

Applications only see virtual keys. The provider key stays in the proxy's environment or secrets store. If a virtual key leaks, you revoke it without rotating the provider key that every service uses.

## 111: How do you restrict a key to some models?

Set the `models` list when you create the key. Requests for any other model name fail with a permission error. Combine this with team membership so a whole team only sees the models it needs.

## 112: How would you isolate spend for a multi-tenant SaaS?

Create one team or user per tenant, with its own budget, and issue keys scoped to that tenant. Tag each request with the tenant ID in `metadata` so logs can be filtered. Set alerts on each tenant's spend so one customer cannot exhaust a shared budget.

## 113: What is the difference between a budget on a key and a budget on a team?

A key budget limits one credential. A team budget limits all keys in the team together. When both are set, a request must pass both checks. Use key budgets for hard per-app caps and team budgets for department caps.

## 114: How do you prevent prompt injection from reaching a provider?

LiteLLM does not solve prompt injection by itself. You can add a guardrail that checks inputs for known attack patterns, and you should separate trusted instructions from user content in your prompts. Treat tool outputs as untrusted data, and limit which tools a model can call.

## 115: How do you keep prompts out of logs for privacy?

Turn off payload logging in the callbacks you use, or redact fields in a custom callback before the data is stored. Logging integrations often store full prompts by default. Review each integration's config, since a secure proxy can still leak content through a log sink.

## 116: How does the proxy handle streaming for latency?

The proxy forwards each chunk from the provider as soon as it arrives, so the client sees the first token quickly. Post-call guardrails that need the full response can break this, because they must wait. Choose streaming-safe guardrails if time to first token matters.

## 117: What is the cost of a fallback in latency?

A fallback happens after the first attempt fails, so the user waits for the failed call plus the backup call. A timeout that is too long makes this worse. Set a short timeout on the primary so the backup starts sooner.

## 118: How would you add a custom provider to LiteLLM?

Implement a provider handler that matches the LiteLLM provider interface, with request translation and response mapping. Register it under a provider prefix so `model` strings can use it. Keep the handler's tests in your repo so upgrades do not break it silently.

## 119: How do you test a custom callback without calling a real provider?

Use a mock model or a provider stub that returns a fixed response. Call the SDK with that model name, then assert that your callback received the expected kwargs and timings. This keeps the test fast and free.

## 120: What are the main failure modes of a proxy deployment?

The database can go down and block key checks, the Redis cache can fail, a bad config can stop startup, and a provider can throttle the whole account. Set health checks, alerts on error rates, and a rollback plan for config changes. Test each failure mode in staging.

## 121: How do you roll out a config change safely?

Keep the config in git, apply it through CI, and deploy to one replica first. Watch error rates and latency, then roll out to the rest. Keep the previous config ready so you can roll back fast.

## 122: How do you monitor LiteLLM in production?

Expose the Prometheus metrics the proxy provides, and alert on request errors, latency, spend per team, and cooldown counts. Combine metrics with request logs for tracing. Set an alert when a model group has no healthy deployments.

## 123: What does the num_retries value cost when a provider has an outage?

Each request that hits the outage makes the retry count extra calls, which adds latency and can raise spend if the provider bills failed calls. Combine retries with cooldowns, so the router stops sending traffic to the broken deployment after a few failures.

## 124: How do you avoid a thundering herd after a cooldown ends?

Many requests can hit a recovering deployment at once, which knocks it down again. Use a short ramp, add jitter to cooldown timing, or send only a few probe requests first. Monitor the deployment's error rate after each recovery.

## 125: How would you size the number of proxy workers?

Start from the CPU count and measure. Each worker handles many concurrent I/O-bound requests, so the limit is usually memory and database connections, not CPU. Load test with your real prompt sizes, because long prompts use more memory per request.

## 126: What is the role of the database connection pool?

Each replica opens a pool of connections to PostgreSQL for key checks and spend writes. If the pool is too small, requests wait for a connection. If it is too large, you exhaust the database. Size the pool so total connections across all replicas stay under the database limit.

## 127: How do you handle a database migration for the proxy?

Run the proxy's schema migration as a separate step before the new replicas start. Old replicas must still work with the new schema during a rolling deploy. Check the release notes for any migration that needs downtime.

## 128: How would you handle a sudden spike in spend on one key?

Check the spend logs to find the feature or user behind it. Lower the key's budget or rate limit to stop the spend while you investigate. Then fix the calling code, not only the limit.

## 129: How do you implement per-user budgets for an end-user app?

Use the `user` field to identify each end user, and create a LiteLLM user with its own budget when they sign up. Issue a key per app, not per user, so you do not run out of keys. Check budgets on each request through the proxy.

## 130: What is the trade-off of one shared key versus many keys?

One shared key is simple but gives no per-caller limits or revocation. Many keys cost more to manage but let you cap and revoke each caller. Most teams use one key per service, plus per-user budgets through the `user` field.

## 131: How does LiteLLM handle tool calling across providers?

LiteLLM maps the OpenAI tool definitions to each provider's tool format, and maps tool call responses back to the OpenAI shape. Support differs by model, so test each model you use with your tool schema. Parallel tool calls and strict schemas are not supported equally everywhere.

## 132: How do you test that all providers in a group return a compatible tool call?

Write one test that sends the same tool definition to each deployment, then checks the returned `tool_calls` shape and arguments. Run it in CI when you change the config. Differences between providers show up quickly this way.

## 133: How would you add structured output to a model that does not support JSON mode?

Ask for JSON in the prompt, parse the output, and validate it with a schema library in your app. Retry with the validation error on failure. Do not rely on the proxy to enforce the format for models that do not support it.

## 134: What is the risk of the drop_params setting in production?

It can silently remove a parameter that changes the result, such as a stop sequence or a response format. The request still succeeds, so the bug can go unnoticed. Use it knowingly, and log or alert when params are dropped in testing.

## 135: How do you avoid vendor-specific bugs in a fallback chain?

A fallback can return a shape that your app did not expect, such as a missing field from a different provider. Validate responses in your app before you use them. Test the full chain with each model in it.

## 136: How does LiteLLM handle provider API version changes?

Provider adapters are updated in the library, so an upgrade can fix a changed endpoint. Pin the LiteLLM version in production and upgrade on a schedule with a test run. Read the release notes for breaking changes before each upgrade.

## 137: How do you pin a LiteLLM version in Docker?

Use a versioned image tag, not `main` or `latest`, so a rebuild does not pull new behavior. Record the tag in your deployment config and change it in a reviewed commit.

```bash
docker run -p 4000:4000 -v "$(pwd)/config.yaml:/app/config.yaml" \
  ghcr.io/berriai/litellm:<pinned-version-tag> --config /app/config.yaml
```

Look up the exact image name and tags in the LiteLLM Docker docs before you use them.

## 138: What does the Node.js client need to handle streaming errors?

A streamed response can fail after it has started, so the client must catch errors inside the loop as well as around the call. Use `for await` with a try block, and close the stream on error. Partial output may need to be discarded.

```javascript
try {
  const stream = await client.chat.completions.create({
    model: "fast-chat",
    messages: [{ role: "user", content: "Write a haiku." }],
    stream: true,
  });
  for await (const chunk of stream) {
    process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
  }
} catch (err) {
  console.error("Stream failed:", err.status, err.message);
}
```

## 139: How do you handle a 429 from the proxy in Node.js?

The openai package throws an `APIError` with a `status` field. A 429 can mean a rate limit on the key, a team budget, or a provider limit, so read the error message. Back off with a delay that grows each time, and cap the retries. Do not retry forever.

## 140: How do you test budget enforcement end to end?

Create a key with a tiny budget, such as one cent, then send requests until the proxy rejects one. Check that the spend log matches the rejection point. Run this in staging after any change to the budget logic.

## 141: What is the role of the master key in key generation with the API?

The `/key/generate` endpoint requires the master key in the Authorization header. Without it, the proxy returns an authentication error. Keep the call in a server-side script, never in a browser.

## 142: How would you build an internal AI gateway for many teams?

Run the proxy with PostgreSQL and Redis, one team per department, and budgets per team. Publish a model catalog through `/v1/models`, and give each team a key scoped to its models. Add logging, guardrails and alerts, and document the naming rules for model groups.

## 143: How do you migrate an app from direct OpenAI calls to the proxy?

Change `baseURL` and the API key in the client, and set the model names to the public names in the config. Then compare response shapes in a test suite. Roll out behind a flag so you can switch back quickly.

## 144: What is the trade-off of routing everything through a proxy?

The proxy adds a network hop and becomes a shared dependency. A failure there affects every app. In return you get one place for keys, budgets, logging and failover. Run it with redundancy, health checks and monitoring.

## 145: How do you handle very long prompts across models with different context sizes?

Set `context_window_fallbacks` so a long prompt goes to a larger model. Count tokens before the call if you want to route by size up front. Mind the cost difference, because larger models cost more per token.

## 146: How would you debug a request that returns a wrong model in the logs?

Check the `model_name` the client sent, then the deployment chosen by the router for that call. Look for cooldowns or a fallback that moved the call. The logs show the provider model used, so compare it with the expected group.

## 147: What is the difference between the SDK and the proxy for cost tracking?

The SDK gives you the cost of one call in your process, and you must store it yourself. The proxy stores cost on every request log and rolls it up per key, team and user. Use the SDK for quick scripts and the proxy for shared spend reports.

## 148: How does LiteLLM handle embeddings batch size limits?

Some providers limit how many inputs one embedding call can take. Split large inputs into batches in your code, and set a batch size under the provider's limit. The response vectors come back in the same order as the inputs.

## 149: How would you evaluate whether a model switch is safe?

Run a fixed test set through the old and new model, score the answers with a rubric or an eval tool, and compare cost and latency. Roll out the switch to a small share of traffic first. Keep the old model in the fallback chain until the new one has proven stable.

## 150: What would you check before going to production with LiteLLM?

Pin the version, set the master key from a secrets store, and use PostgreSQL and Redis for shared state. Configure budgets, rate limits and fallbacks, and test each failure mode. Add logging, metrics, alerts and a documented rollback, and review what the callbacks store.
