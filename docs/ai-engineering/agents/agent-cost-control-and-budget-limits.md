# Agent Cost Control and Budget Limits Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about controlling what AI agents spend: 50 easy, 50 moderate and 50 advanced. The answers target the Claude Agent SDK (TypeScript, `maxTurns` and `maxBudgetUsd`), the Anthropic Messages API (usage fields, prompt caching and the Message Batches API), the OpenAI Agents SDK for JavaScript (`maxTurns`), the Vercel AI SDK 5 and later (`stopWhen` with `stepCountIs`), and the LiteLLM proxy for keys and budgets. Prices change often, so the answers describe how costs are counted and limited rather than quoting rates.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why do AI agents cost more than a single model call?](#1-why-do-ai-agents-cost-more-than-a-single-model-call)
- [2: What is a token?](#2-what-is-a-token)
- [3: What is the difference between input tokens and output tokens?](#3-what-is-the-difference-between-input-tokens-and-output-tokens)
- [4: What are cached input tokens?](#4-what-are-cached-input-tokens)
- [5: What are reasoning tokens?](#5-what-are-reasoning-tokens)
- [6: Where do you find token counts in a Messages API response?](#6-where-do-you-find-token-counts-in-a-messages-api-response)
- [7: What does max_tokens do?](#7-what-does-max_tokens-do)
- [8: What is a turn in an agent loop?](#8-what-is-a-turn-in-an-agent-loop)
- [9: What is maxTurns in the Claude Agent SDK?](#9-what-is-maxturns-in-the-claude-agent-sdk)
- [10: What is maxBudgetUsd in the Claude Agent SDK?](#10-what-is-maxbudgetusd-in-the-claude-agent-sdk)
- [11: Is the Claude Agent SDK cost figure exact?](#11-is-the-claude-agent-sdk-cost-figure-exact)
- [12: What is maxTurns in the OpenAI Agents SDK for JavaScript?](#12-what-is-maxturns-in-the-openai-agents-sdk-for-javascript)
- [13: What is stopWhen in the Vercel AI SDK?](#13-what-is-stopwhen-in-the-vercel-ai-sdk)
- [14: What is a step in the Vercel AI SDK?](#14-what-is-a-step-in-the-vercel-ai-sdk)
- [15: Why does the context grow in an agent loop?](#15-why-does-the-context-grow-in-an-agent-loop)
- [16: What is a tool result?](#16-what-is-a-tool-result)
- [17: Why should you limit the size of tool results?](#17-why-should-you-limit-the-size-of-tool-results)
- [18: What is context compaction?](#18-what-is-context-compaction)
- [19: What is prompt caching?](#19-what-is-prompt-caching)
- [20: What is a cache breakpoint in the Anthropic API?](#20-what-is-a-cache-breakpoint-in-the-anthropic-api)
- [21: What invalidates a prompt cache?](#21-what-invalidates-a-prompt-cache)
- [22: What is the Message Batches API?](#22-what-is-the-message-batches-api)
- [23: What is a rate limit?](#23-what-is-a-rate-limit)
- [24: What is a budget limit?](#24-what-is-a-budget-limit)
- [25: What is a per-run budget?](#25-what-is-a-per-run-budget)
- [26: What is a per-user budget?](#26-what-is-a-per-user-budget)
- [27: What is a runaway agent loop?](#27-what-is-a-runaway-agent-loop)
- [28: Why do agents sometimes repeat the same tool call?](#28-why-do-agents-sometimes-repeat-the-same-tool-call)
- [29: What is an LLM gateway?](#29-what-is-an-llm-gateway)
- [30: What is LiteLLM?](#30-what-is-litellm)
- [31: What is OpenRouter?](#31-what-is-openrouter)
- [32: What is Portkey?](#32-what-is-portkey)
- [33: What is a virtual key?](#33-what-is-a-virtual-key)
- [34: What is cost attribution?](#34-what-is-cost-attribution)
- [35: What should a cost log record for each model call?](#35-what-should-a-cost-log-record-for-each-model-call)
- [36: What is an alert in cost control?](#36-what-is-an-alert-in-cost-control)
- [37: What is a hard limit versus a soft limit?](#37-what-is-a-hard-limit-versus-a-soft-limit)
- [38: What is max_tokens versus a budget?](#38-what-is-max_tokens-versus-a-budget)
- [39: Does a shorter system prompt always save money?](#39-does-a-shorter-system-prompt-always-save-money)
- [40: What is a cheaper model used for in an agent?](#40-what-is-a-cheaper-model-used-for-in-an-agent)
- [41: What is retry cost?](#41-what-is-retry-cost)
- [42: Are failed API calls billed?](#42-are-failed-api-calls-billed)
- [43: What is streaming's effect on cost?](#43-what-is-streamings-effect-on-cost)
- [44: What is a token count estimate before a call?](#44-what-is-a-token-count-estimate-before-a-call)
- [45: Why track spend per tenant in a multi-tenant app?](#45-why-track-spend-per-tenant-in-a-multi-tenant-app)
- [46: What is the difference between tokens and cost?](#46-what-is-the-difference-between-tokens-and-cost)
- [47: Why should you set a default maxTurns value in your code?](#47-why-should-you-set-a-default-maxturns-value-in-your-code)
- [48: What happens when an agent hits its turn limit?](#48-what-happens-when-an-agent-hits-its-turn-limit)
- [49: What is a cost estimate per task?](#49-what-is-a-cost-estimate-per-task)
- [50: Why is it useful to log the reason a run stopped?](#50-why-is-it-useful-to-log-the-reason-a-run-stopped)

### Moderate Questions (51-100)

- [51: How do you stop a Claude Agent SDK run when it gets too expensive?](#51-how-do-you-stop-a-claude-agent-sdk-run-when-it-gets-too-expensive)
- [52: Why might a budget run go slightly over the cap?](#52-why-might-a-budget-run-go-slightly-over-the-cap)
- [53: How do you handle maxTurns in the OpenAI Agents SDK for JavaScript?](#53-how-do-you-handle-maxturns-in-the-openai-agents-sdk-for-javascript)
- [54: How do you cap steps in the Vercel AI SDK?](#54-how-do-you-cap-steps-in-the-vercel-ai-sdk)
- [55: How do you read the total usage of a multi-step run in the Vercel AI SDK?](#55-how-do-you-read-the-total-usage-of-a-multi-step-run-in-the-vercel-ai-sdk)
- [56: How do you read usage from an OpenAI response?](#56-how-do-you-read-usage-from-an-openai-response)
- [57: How do you write a cost tracker for a Messages API loop?](#57-how-do-you-write-a-cost-tracker-for-a-messages-api-loop)
- [58: How do you add a cache breakpoint to a system prompt in the Anthropic API?](#58-how-do-you-add-a-cache-breakpoint-to-a-system-prompt-in-the-anthropic-api)
- [59: Why does prompt caching sometimes show zero cache reads?](#59-why-does-prompt-caching-sometimes-show-zero-cache-reads)
- [60: How do you keep tool definitions cache friendly?](#60-how-do-you-keep-tool-definitions-cache-friendly)
- [61: Where should dynamic data go in a cached prompt?](#61-where-should-dynamic-data-go-in-a-cached-prompt)
- [62: How do you use the Message Batches API for an agent eval?](#62-how-do-you-use-the-message-batches-api-for-an-agent-eval)
- [63: How long does a batch take to finish?](#63-how-long-does-a-batch-take-to-finish)
- [64: How do you pick a model for each step of an agent?](#64-how-do-you-pick-a-model-for-each-step-of-an-agent)
- [65: What is a model cascade?](#65-what-is-a-model-cascade)
- [66: What are the risks of model routing?](#66-what-are-the-risks-of-model-routing)
- [67: How do you stop a tool from returning too much data?](#67-how-do-you-stop-a-tool-from-returning-too-much-data)
- [68: What is a good way to handle a large file in an agent?](#68-what-is-a-good-way-to-handle-a-large-file-in-an-agent)
- [69: How do you detect a runaway loop in code?](#69-how-do-you-detect-a-runaway-loop-in-code)
- [70: What is a no progress check?](#70-what-is-a-no-progress-check)
- [71: How do you set a per-user daily budget?](#71-how-do-you-set-a-per-user-daily-budget)
- [72: Why reserve an estimate before a run instead of checking after?](#72-why-reserve-an-estimate-before-a-run-instead-of-checking-after)
- [73: How do you apply rate limits and budgets together?](#73-how-do-you-apply-rate-limits-and-budgets-together)
- [74: What does a LiteLLM virtual key with max_budget do?](#74-what-does-a-litellm-virtual-key-with-max_budget-do)
- [75: What is a team budget in LiteLLM?](#75-what-is-a-team-budget-in-litellm)
- [76: How do you attribute cost to a feature inside one agent?](#76-how-do-you-attribute-cost-to-a-feature-inside-one-agent)
- [77: What metadata should go with each model call?](#77-what-metadata-should-go-with-each-model-call)
- [78: How do you handle a request that is over the budget?](#78-how-do-you-handle-a-request-that-is-over-the-budget)
- [79: How do you test a cost limit?](#79-how-do-you-test-a-cost-limit)
- [80: Why should a cost limit be enforced on the server?](#80-why-should-a-cost-limit-be-enforced-on-the-server)
- [81: How do you pass a budget to a background job?](#81-how-do-you-pass-a-budget-to-a-background-job)
- [82: How do you handle a retry loop with a budget?](#82-how-do-you-handle-a-retry-loop-with-a-budget)
- [83: What is an idempotency issue in agent cost control?](#83-what-is-an-idempotency-issue-in-agent-cost-control)
- [84: How do you control costs for a long conversation?](#84-how-do-you-control-costs-for-a-long-conversation)
- [85: What is a sliding window of messages?](#85-what-is-a-sliding-window-of-messages)
- [86: How do you keep tool definitions small?](#86-how-do-you-keep-tool-definitions-small)
- [87: What is a cost guardrail for web search tools?](#87-what-is-a-cost-guardrail-for-web-search-tools)
- [88: How do you limit the output length of an agent?](#88-how-do-you-limit-the-output-length-of-an-agent)
- [89: What is the stop reason max_tokens used for in cost control?](#89-what-is-the-stop-reason-max_tokens-used-for-in-cost-control)
- [90: How does extended thinking affect cost?](#90-how-does-extended-thinking-affect-cost)
- [91: How do you find the most expensive runs?](#91-how-do-you-find-the-most-expensive-runs)
- [92: What is a cost dashboard for an agent product?](#92-what-is-a-cost-dashboard-for-an-agent-product)
- [93: What is a cache hit rate?](#93-what-is-a-cache-hit-rate)
- [94: How do you warm a prompt cache?](#94-how-do-you-warm-a-prompt-cache)
- [95: Does a cache write cost more than a normal input token?](#95-does-a-cache-write-cost-more-than-a-normal-input-token)
- [96: How do you handle budgets for multiple agents working together?](#96-how-do-you-handle-budgets-for-multiple-agents-working-together)
- [97: What is a step budget in a planner and executor setup?](#97-what-is-a-step-budget-in-a-planner-and-executor-setup)
- [98: How should an agent report a budget stop to the user?](#98-how-should-an-agent-report-a-budget-stop-to-the-user)
- [99: How do you resume a run that stopped at the budget?](#99-how-do-you-resume-a-run-that-stopped-at-the-budget)
- [100: What is a cost review process for a new agent feature?](#100-what-is-a-cost-review-process-for-a-new-agent-feature)

### Advanced Questions (101-150)

- [101: How do you enforce a budget correctly across many parallel workers?](#101-how-do-you-enforce-a-budget-correctly-across-many-parallel-workers)
- [102: Why is an estimate needed before a call if the real cost is known only after?](#102-why-is-an-estimate-needed-before-a-call-if-the-real-cost-is-known-only-after)
- [103: How do you choose the reservation amount?](#103-how-do-you-choose-the-reservation-amount)
- [104: What happens if the process crashes after the call but before the settle step?](#104-what-happens-if-the-process-crashes-after-the-call-but-before-the-settle-step)
- [105: How do you reconcile your cost log with the provider bill?](#105-how-do-you-reconcile-your-cost-log-with-the-provider-bill)
- [106: Why version the price table?](#106-why-version-the-price-table)
- [107: How do you handle a provider that does not return usage for a stream?](#107-how-do-you-handle-a-provider-that-does-not-return-usage-for-a-stream)
- [108: What is the cost of a subagent in a multi-agent design?](#108-what-is-the-cost-of-a-subagent-in-a-multi-agent-design)
- [109: How do you design budget inheritance for nested agents?](#109-how-do-you-design-budget-inheritance-for-nested-agents)
- [110: Why can a child budget exceed the parent budget if you do not check it?](#110-why-can-a-child-budget-exceed-the-parent-budget-if-you-do-not-check-it)
- [111: How does a gateway like LiteLLM help with cost control at scale?](#111-how-does-a-gateway-like-litellm-help-with-cost-control-at-scale)
- [112: What are the risks of a gateway in the middle of your agent calls?](#112-what-are-the-risks-of-a-gateway-in-the-middle-of-your-agent-calls)
- [113: What does fail open mean for a budget check?](#113-what-does-fail-open-mean-for-a-budget-check)
- [114: How do you cap spend across many tenants on a shared key?](#114-how-do-you-cap-spend-across-many-tenants-on-a-shared-key)
- [115: What is fair sharing of a budget between tenants?](#115-what-is-fair-sharing-of-a-budget-between-tenants)
- [116: How do you prioritize jobs when the budget is almost used up?](#116-how-do-you-prioritize-jobs-when-the-budget-is-almost-used-up)
- [117: What is a circuit breaker for an agent?](#117-what-is-a-circuit-breaker-for-an-agent)
- [118: How do you detect a cost anomaly?](#118-how-do-you-detect-a-cost-anomaly)
- [119: What is a cost per successful task metric?](#119-what-is-a-cost-per-successful-task-metric)
- [120: How do you measure the effect of a prompt change on cost?](#120-how-do-you-measure-the-effect-of-a-prompt-change-on-cost)
- [121: How do you test for cost regressions in CI?](#121-how-do-you-test-for-cost-regressions-in-ci)
- [122: Why does a fixed model version matter for cost tests?](#122-why-does-a-fixed-model-version-matter-for-cost-tests)
- [123: How can tokenizer changes affect your budget?](#123-how-can-tokenizer-changes-affect-your-budget)
- [124: How do you use a count endpoint for a precise reservation?](#124-how-do-you-use-a-count-endpoint-for-a-precise-reservation)
- [125: What is a batch-aware budget?](#125-what-is-a-batch-aware-budget)
- [126: How do you handle cached input tokens in a budget model?](#126-how-do-you-handle-cached-input-tokens-in-a-budget-model)
- [127: What happens to a cache when the same prompt is used by two tenants?](#127-what-happens-to-a-cache-when-the-same-prompt-is-used-by-two-tenants)
- [128: What is a semantic cache and what risks does it add?](#128-what-is-a-semantic-cache-and-what-risks-does-it-add)
- [129: How do you enforce a per-request timeout that also limits cost?](#129-how-do-you-enforce-a-per-request-timeout-that-also-limits-cost)
- [130: How do you stop a run that is waiting for a human?](#130-how-do-you-stop-a-run-that-is-waiting-for-a-human)
- [131: What is a compaction policy with a cost goal?](#131-what-is-a-compaction-policy-with-a-cost-goal)
- [132: How do you compare summarization and truncation for cost?](#132-how-do-you-compare-summarization-and-truncation-for-cost)
- [133: What is prompt compression and when is it useful?](#133-what-is-prompt-compression-and-when-is-it-useful)
- [134: How should retrieval affect the cost of an agent?](#134-how-should-retrieval-affect-the-cost-of-an-agent)
- [135: How do you handle a model that is cheaper but slower?](#135-how-do-you-handle-a-model-that-is-cheaper-but-slower)
- [136: What is a fallback chain for cost and reliability?](#136-what-is-a-fallback-chain-for-cost-and-reliability)
- [137: How do you avoid retry storms that multiply cost?](#137-how-do-you-avoid-retry-storms-that-multiply-cost)
- [138: How do you account for the cost of a failed tool call?](#138-how-do-you-account-for-the-cost-of-a-failed-tool-call)
- [139: What is an SLO for agent cost?](#139-what-is-an-slo-for-agent-cost)
- [140: How do you run an incident response for a cost spike?](#140-how-do-you-run-an-incident-response-for-a-cost-spike)
- [141: What data should a runaway loop postmortem include?](#141-what-data-should-a-runaway-loop-postmortem-include)
- [142: How do you protect against prompt injection that causes extra spend?](#142-how-do-you-protect-against-prompt-injection-that-causes-extra-spend)
- [143: Why must budget checks live outside the model?](#143-why-must-budget-checks-live-outside-the-model)
- [144: How do you design the state of a budgeted agent for recovery?](#144-how-do-you-design-the-state-of-a-budgeted-agent-for-recovery)
- [145: What is idempotent settlement?](#145-what-is-idempotent-settlement)
- [146: How do you protect a budget store from being the bottleneck?](#146-how-do-you-protect-a-budget-store-from-being-the-bottleneck)
- [147: What is the trade-off between a strict and a loose budget?](#147-what-is-the-trade-off-between-a-strict-and-a-loose-budget)
- [148: How do you design a cost-aware agent API for the front end?](#148-how-do-you-design-a-cost-aware-agent-api-for-the-front-end)
- [149: How do you tune a turn cap for a task type?](#149-how-do-you-tune-a-turn-cap-for-a-task-type)
- [150: What is a complete cost control design for a production agent?](#150-what-is-a-complete-cost-control-design-for-a-production-agent)

---

# Easy Questions (1-50)

## 1: Why do AI agents cost more than a single model call?

An agent calls the model many times in a loop. Each call sends the whole conversation so far again, and the model may call tools that lead to more calls. One user request can turn into dozens of model calls, so the cost grows with the number of steps, not just with the length of one prompt.

## 2: What is a token?

A token is a small piece of text that the model reads or writes. It is often a word, part of a word or a punctuation mark. Providers bill by the number of tokens in the input and the output, so token counts are the main unit for cost work.

## 3: What is the difference between input tokens and output tokens?

Input tokens are everything you send to the model: the system prompt, the tool definitions, the chat history and tool results. Output tokens are what the model writes back, including tool call arguments. Output tokens are usually priced higher than input tokens, so long answers and long reasoning cost more per token.

## 4: What are cached input tokens?

Cached input tokens are input tokens that the provider already has stored from an earlier request with the same prefix. The provider charges less for them than for fresh input tokens. Caching only helps when the start of the prompt stays the same from one call to the next.

## 5: What are reasoning tokens?

Reasoning tokens are the tokens a model uses to think before it answers. They are not shown as normal answer text, but many providers bill them as output. OpenAI reports them in `usage.completion_tokens_details.reasoning_tokens`. If you only count visible text, you will undercount the real cost.

## 6: Where do you find token counts in a Messages API response?

The response has a `usage` object. For the Anthropic Messages API it includes `input_tokens` and `output_tokens`, plus `cache_creation_input_tokens` and `cache_read_input_tokens` when prompt caching is used. You read these fields after each call and add them to your own cost log.

```js
const response = await client.messages.create({
  model: MODEL,
  max_tokens: 1024,
  messages: [{ role: "user", content: "Summarize this ticket." }],
});

const {
  input_tokens,
  output_tokens,
  cache_read_input_tokens = 0,
} = response.usage;
console.log({ input_tokens, output_tokens, cache_read_input_tokens });
```

## 7: What does max_tokens do?

`max_tokens` sets the most output tokens the model may produce in one response. It limits the size of a single reply, not the whole agent run. If the reply hits the limit, the response ends early with a stop reason that says so, and the answer may be cut off.

## 8: What is a turn in an agent loop?

A turn is one round trip to the model. The model reads the messages, returns text or tool calls, and then the loop runs any tools and sends the results back. Turn limits count these round trips, so a turn is one model call, not one tool call.

## 9: What is maxTurns in the Claude Agent SDK?

`maxTurns` is an option on the `query()` call that caps how many agentic turns the run may take. When the cap is reached, the run stops and the final result message has the subtype `error_max_turns`. It has no default value, so you should set it yourself.

## 10: What is maxBudgetUsd in the Claude Agent SDK?

`maxBudgetUsd` stops a run when its estimated cost reaches the amount you give, in US dollars. The result subtype is `error_max_budget_usd`. The cost is an estimate from the SDK's price table, so keep some margin below your real limit.

## 11: Is the Claude Agent SDK cost figure exact?

No. The `total_cost_usd` value is an estimate from a price table that ships with the SDK. It is useful for stopping runs and for dashboards, but you should compare it with the billing data from your provider when you need exact numbers.

## 12: What is maxTurns in the OpenAI Agents SDK for JavaScript?

It is an option you pass to `run()` that limits the number of model calls in one agent run. The default is 10. When the limit is reached, the SDK throws `MaxTurnsExceededError`, unless you pass `null` to turn the limit off.

## 13: What is stopWhen in the Vercel AI SDK?

`stopWhen` tells `generateText` or `streamText` when to stop running steps in a tool loop. You pass `stepCountIs(n)` to cap the number of steps. Without `stopWhen`, a call with tools can stop after one step, so check the docs for your version.

```js
import { generateText, stepCountIs } from "ai";

const result = await generateText({
  model,
  tools,
  prompt: "Find the order status for order 4421.",
  stopWhen: stepCountIs(8),
});
```

## 14: What is a step in the Vercel AI SDK?

A step is one model call and the tool calls and results that come from it. A multi-step run with tools repeats steps until the model gives a final answer or a stop condition is met. Each step adds input and output tokens to the bill.

## 15: Why does the context grow in an agent loop?

Each new call sends the earlier messages again, plus the new tool results. So the input grows with every turn. Ten turns do not cost ten times the first turn, because the later turns carry more history.

## 16: What is a tool result?

A tool result is the output your code returns to the model after a tool runs. It becomes input tokens on the next call. A large tool result, such as a full web page or a big JSON response, can be the biggest cost in a loop.

## 17: Why should you limit the size of tool results?

Tool results stay in the history and are sent again on every later turn. A 50 KB result read at turn 2 is paid for again at turns 3, 4 and so on. Trimming results to what the model needs cuts the input cost at every step.

## 18: What is context compaction?

Context compaction shortens the conversation when it gets long. An older part of the history is replaced by a summary, and only the summary and the recent messages are sent. It lowers input tokens but can lose detail, so it is a trade-off.

## 19: What is prompt caching?

Prompt caching lets the provider store the start of a prompt and reuse it on later calls. The cached part is billed at a lower rate than fresh input. The system prompt and tool definitions are good candidates, because they rarely change.

## 20: What is a cache breakpoint in the Anthropic API?

A cache breakpoint is a marker, set with `cache_control`, that tells the API to cache everything up to that point. The prefix up to the marker must match exactly on later calls. Anything after the last breakpoint is not cached.

## 21: What invalidates a prompt cache?

A change to any part of the prefix before the cache marker invalidates it. Common causes are a changed system prompt, a reordered tool list, a timestamp near the top of the prompt, or a different model. A cache miss means you pay the full input price again.

## 22: What is the Message Batches API?

The Message Batches API accepts many requests at once and processes them asynchronously. Batch usage is billed at a lower rate than real-time calls, with the same token counting. It suits jobs that do not need an answer right away, such as nightly evaluations or bulk labeling.

## 23: What is a rate limit?

A rate limit caps how many requests or tokens you can send in a time window. When you go over it, the API returns an error, usually HTTP 429. Rate limits protect the provider and your own system, but they do not track money on their own.

## 24: What is a budget limit?

A budget limit caps how much money a run, user, team or key may spend in a set period. Unlike a rate limit, it is about dollars. When the budget is used up, the call is blocked or the run stops.

## 25: What is a per-run budget?

A per-run budget is a cap on the spend of one agent run, for example one user task or one job. It stops a single run from costing too much. Per-run limits do not stop a user from starting many runs, so you also need user-level limits.

## 26: What is a per-user budget?

A per-user budget caps the total spend for one end user over a period, such as a day or a month. Your app checks it before it starts an agent run. It is the main protection against one account using most of your API budget.

## 27: What is a runaway agent loop?

A runaway loop is an agent that keeps calling tools or the model without finishing. It might repeat the same failing tool call or fight with itself. Without a turn limit or budget cap, it can run for hours and spend a lot of money.

## 28: Why do agents sometimes repeat the same tool call?

The model can get the same error again and again and keep retrying with small changes. It can also lose track of what it already did when the context is long. Loop detection and a turn cap stop this before it spends too much.

## 29: What is an LLM gateway?

An LLM gateway is a proxy between your app and the model providers. It handles keys, routing, logging, rate limits and budgets in one place. Examples are LiteLLM, Portkey and OpenRouter.

## 30: What is LiteLLM?

LiteLLM is an open source library and proxy server that gives one OpenAI-style API for many model providers. The proxy can issue virtual keys with spend limits, log cost per request and route calls to fallback models.

## 31: What is OpenRouter?

OpenRouter is a hosted service that gives one API endpoint for many models from different providers. It bills you through its own account and reports the cost of each request. It is useful when you want to switch models without changing your code.

## 32: What is Portkey?

Portkey is an AI gateway that sits between your app and model providers. It offers logging, caching, retries, fallbacks and budget or cost controls. You point your SDK at its base URL and it forwards requests to the provider.

## 33: What is a virtual key?

A virtual key is a key that your gateway issues to a user, team or app. The gateway maps it to the real provider keys and applies limits to it. You can revoke or cap a virtual key without touching the provider's master key.

## 34: What is cost attribution?

Cost attribution means tagging each model call with who or what caused it, such as a user ID, feature name, tenant or agent run ID. Then you can add up the spend for each tag. Without tags, you only know the total bill.

## 35: What should a cost log record for each model call?

It should record the model name, input tokens, output tokens, cached tokens, the estimated cost, a timestamp, a user or tenant ID, a run ID and the step number. With these fields you can find which users and features cost the most.

## 36: What is an alert in cost control?

An alert is a notification that fires when spend crosses a threshold, such as 50 percent of the daily budget or a sudden jump in calls per minute. Alerts tell you about problems early, while a hard limit stops the spend. Use both.

## 37: What is a hard limit versus a soft limit?

A hard limit stops the call or run when the cap is reached. A soft limit only warns or logs, and the work continues. Hard limits protect your money, and soft limits give you time to decide.

## 38: What is max_tokens versus a budget?

`max_tokens` limits one response in tokens. A budget limits the total money over a run or a period. A single call can be cheap and still be part of an expensive run, so you need both kinds of limit.

## 39: Does a shorter system prompt always save money?

It saves input tokens on every call, so it helps most in long loops. But removing needed instructions can cause more failed steps and retries, which cost more. Measure the total cost per task, not only the prompt size.

## 40: What is a cheaper model used for in an agent?

A smaller, cheaper model can handle simple steps such as classifying a request, formatting output or picking a tool. A larger model is kept for hard reasoning. This is called model routing, and it lowers the average cost per task.

## 41: What is retry cost?

Retry cost is the extra spend from calls that fail and get sent again. Some failures, such as a timeout after the model has already produced many tokens, still bill for the work done. Retries should have a limit and a backoff.

## 42: Are failed API calls billed?

It depends on the provider and the kind of failure. Errors before processing, such as a bad request, are usually not billed. A call that fails after the model generated tokens may still be billed for the tokens it produced. Check the provider's billing rules.

## 43: What is streaming's effect on cost?

Streaming does not change the price per token. It changes when you see the output. If you stop a stream early, you still pay for the tokens that were generated before you stopped, so the usage numbers may arrive only at the end.

## 44: What is a token count estimate before a call?

It is an estimate of input tokens before you send a request. Anthropic provides a token counting endpoint for this. You can use it to refuse oversized requests or to decide if a request needs a cheaper model.

## 45: Why track spend per tenant in a multi-tenant app?

Each tenant may pay a different plan, and one large tenant can use most of the shared budget. Tenant-level tracking lets you set limits that match each plan and find the customers who cost the most.

## 46: What is the difference between tokens and cost?

Tokens are a count of units, and cost is the money you pay for those units. The same tokens can cost different amounts depending on the model, the cache hit and whether the request was batched. Track both.

## 47: Why should you set a default maxTurns value in your code?

Without a default, a bug or an unusual input can keep the loop going forever. A default cap makes sure every run ends. You can raise the limit for specific tasks when you know they need more steps.

## 48: What happens when an agent hits its turn limit?

The run stops with an error or a special result, depending on the SDK. Your code should catch that case, save the partial result and tell the user what happened. It should not treat the stop as a crash that retries forever.

## 49: What is a cost estimate per task?

It is the expected spend for one kind of job, based on past runs. For example, a bug fix task might average 40 cents with a 95th percentile of $1.20. You use these estimates to set budgets and to spot tasks that cost more than expected.

## 50: Why is it useful to log the reason a run stopped?

A stop reason such as end of turn, max tokens, turn limit or budget exceeded tells you what to fix. If many runs hit the turn limit, the prompt or tools may need work. If many runs hit the budget, the budget may be too low or the agent may loop.

# Moderate Questions (51-100)

## 51: How do you stop a Claude Agent SDK run when it gets too expensive?

Pass `maxBudgetUsd` in the `options` object of `query()`. Read the final `result` message, and check whether `subtype` is `error_max_budget_usd`. Log the run's `total_cost_usd` so you can compare it with your own limits.

```js
import { query } from "@anthropic-ai/claude-agent-sdk";

async function runTask(prompt) {
  let result;
  for await (const message of query({
    prompt,
    options: { maxTurns: 25, maxBudgetUsd: 2 },
  })) {
    if (message.type === "result") result = message;
  }
  return { subtype: result.subtype, cost: result.total_cost_usd };
}
```

## 52: Why might a budget run go slightly over the cap?

The budget is checked after each model response arrives. The response that crosses the cap still finishes and is billed. Work done by subagents before they stop can also add cost. So you should set the cap a bit below the amount you can afford to lose.

## 53: How do you handle maxTurns in the OpenAI Agents SDK for JavaScript?

Pass `maxTurns` in the options to `run()`. Catch `MaxTurnsExceededError` if you want to handle the stop yourself. The `errorHandlers` option can return a final output instead of throwing, which lets you save a partial answer.

```js
import { Agent, run, MaxTurnsExceededError } from "@openai/agents";

const agent = new Agent({
  name: "support",
  instructions: "Answer billing questions.",
  tools: [],
});

try {
  const result = await run(agent, "Why was I charged twice?", { maxTurns: 8 });
  console.log(result.finalOutput);
} catch (err) {
  if (err instanceof MaxTurnsExceededError) {
    console.warn("Stopped after 8 turns");
  } else {
    throw err;
  }
}
```

## 54: How do you cap steps in the Vercel AI SDK?

Pass `stopWhen: stepCountIs(n)` to `generateText` or `streamText`. You can also pass an array of conditions, and the loop stops when any of them is true. Combine a step count with a check for a final tool call so the loop ends early when the work is done.

## 55: How do you read the total usage of a multi-step run in the Vercel AI SDK?

The result object has `usage`, which is the usage of the last step, and `totalUsage`, which adds up all steps. Use `totalUsage` for billing. Logging only the last step's usage undercounts a tool loop.

## 56: How do you read usage from an OpenAI response?

The response has a `usage` object with `prompt_tokens`, `completion_tokens` and `total_tokens` in the Chat Completions API. Cached input is reported in `prompt_tokens_details.cached_tokens`. Reasoning tokens are in `completion_tokens_details.reasoning_tokens`.

## 57: How do you write a cost tracker for a Messages API loop?

Wrap each `messages.create` call in a function that reads the `usage` object, multiplies each count by your price table for that model, and adds the result to a running total for the run. Store the total with the run ID and user ID. Keep the price table in config so you can update it without changing the code.

```js
// Dollars per million tokens. Load this from config, and keep it in sync
// with the provider's pricing page.
const PRICES = {
  [MODEL]: {
    input: PRICE_INPUT,
    output: PRICE_OUTPUT,
    cacheRead: PRICE_CACHE_READ,
    cacheWrite: PRICE_CACHE_WRITE,
  },
};

function costOf(model, usage) {
  const p = PRICES[model];
  const per = 1 / 1_000_000;
  return (
    (usage.input_tokens ?? 0) * p.input * per +
    (usage.output_tokens ?? 0) * p.output * per +
    (usage.cache_read_input_tokens ?? 0) * p.cacheRead * per +
    (usage.cache_creation_input_tokens ?? 0) * p.cacheWrite * per
  );
}
```

The price constants are read from config for the same reason: prices change, and a stale table gives wrong totals.

## 58: How do you add a cache breakpoint to a system prompt in the Anthropic API?

Put the stable part of the prompt in a `system` text block and add `cache_control: { type: "ephemeral" }` to that block. Keep the content of the block identical from call to call. Put changing content, such as the user message, after the block.

```js
const response = await client.messages.create({
  model: MODEL,
  max_tokens: 1024,
  system: [
    {
      type: "text",
      text: LONG_STABLE_INSTRUCTIONS,
      cache_control: { type: "ephemeral" },
    },
  ],
  messages: [{ role: "user", content: userText }],
});
```

## 59: Why does prompt caching sometimes show zero cache reads?

The prefix may be shorter than the minimum size the model accepts for caching, so nothing is stored. The prefix may also differ from the earlier call by even one character. Check the `cache_creation_input_tokens` and `cache_read_input_tokens` fields on each response to see what happened.

## 60: How do you keep tool definitions cache friendly?

Keep the tool list in the same order on every call, and keep the tool schemas stable. If you add or remove tools per user, the prefix changes and the cache for the shared part may break. Put the tools before the chat messages so they are part of the cached prefix.

## 61: Where should dynamic data go in a cached prompt?

Dynamic data, such as the current time, the user's name or search results, should go after the cache breakpoint. Putting it in the system prompt changes the prefix on every call, which stops the cache from ever hitting.

## 62: How do you use the Message Batches API for an agent eval?

Create a batch with one request per test case, each with a `custom_id`. Poll until the batch ends, then read the results by `custom_id`. Batches suit evals because nobody waits for each answer, and the lower price applies to all tokens.

```js
const batch = await client.messages.batches.create({
  requests: cases.map((c) => ({
    custom_id: c.id,
    params: {
      model: MODEL,
      max_tokens: 512,
      messages: [{ role: "user", content: c.prompt }],
    },
  })),
});
console.log(batch.id, batch.processing_status);
```

## 63: How long does a batch take to finish?

Batches run asynchronously and can take up to 24 hours. Many finish much sooner, but you should not design a user-facing path around that. Store the batch ID, poll for completion, and handle a batch that expires before it finishes.

## 64: How do you pick a model for each step of an agent?

Measure how each step performs with a cheap model and a strong one on a test set. Use the cheap model for steps like routing, extraction and formatting, and keep the strong model for planning and hard reasoning. Route by step type, not by user, so you can see where the money goes.

## 65: What is a model cascade?

A cascade tries a cheap model first and only calls a stronger model when a check fails. The check can be a schema validation, a confidence score or a rule. A cascade lowers the average cost when most requests are easy.

## 66: What are the risks of model routing?

A wrong route can send a hard task to a weak model, which then gives a bad answer and makes the user retry. That retry costs more than the saved tokens. Track quality next to cost so routing does not hide failures.

## 67: How do you stop a tool from returning too much data?

Return only the fields the model needs, and cap the size of the text. For example, return the top 10 rows and a count of the rest. Tell the model that the result was cut, so it can ask for more if it needs to.

```js
function truncateToolResult(text, maxChars = 8000) {
  if (text.length <= maxChars) return text;
  return `${text.slice(0, maxChars)}\n[truncated: ${text.length - maxChars} more characters]`;
}
```

## 68: What is a good way to handle a large file in an agent?

Do not put the whole file in the context. Give the agent a tool that reads a line range or searches the file, so it reads only the part it needs. This keeps each turn small and the total cost lower.

## 69: How do you detect a runaway loop in code?

Track a fingerprint of each tool call, such as the tool name and a hash of its arguments. If the same fingerprint appears three times in a row, or the same error repeats, stop the run and report it. Combine this with a turn cap and a budget cap.

## 70: What is a no progress check?

A no progress check looks at whether the agent's state has changed over the last few turns. If the files, the answers or the test results are the same as before, the run is stuck. The check can be a simple hash of the output compared across turns.

## 71: How do you set a per-user daily budget?

Store a running total per user per day in a database or cache. Before a run starts, check the total against the user's limit. Add the cost of each finished call to the total. Use an atomic increment so two parallel runs cannot both pass the check.

```js
async function reserveBudget(redis, userId, estimateUsd, limitUsd) {
  const key = `spend:${userId}:${new Date().toISOString().slice(0, 10)}`;
  const spent = await redis.incrbyfloat(key, estimateUsd);
  await redis.expire(key, 60 * 60 * 48);
  if (Number(spent) > limitUsd) {
    await redis.incrbyfloat(key, -estimateUsd);
    return false;
  }
  return true;
}
```

## 72: Why reserve an estimate before a run instead of checking after?

Without a reservation, many parallel runs can all pass the check at the same time and overspend together. A reservation takes the expected cost up front. After the run, you adjust the reservation to the real cost.

## 73: How do you apply rate limits and budgets together?

Rate limits control how fast a user or key can send requests, and budgets control how much money they can use. Check the rate limit first because it is cheap to check. Then check the budget. A request must pass both to run.

## 74: What does a LiteLLM virtual key with max_budget do?

When you create a key with `max_budget` and `budget_duration`, the proxy tracks the spend for that key. Requests made with the key are refused once the budget is used up in the current window. The key is tied to a team or user, so you can cap spend per app without sharing the provider key.

```js
const res = await fetch(`${PROXY_URL}/key/generate`, {
  method: "POST",
  headers: {
    Authorization: `Bearer ${ADMIN_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    team_id: "support-team",
    max_budget: 50,
    budget_duration: "30d",
  }),
});
const { key } = await res.json();
```

## 75: What is a team budget in LiteLLM?

A team budget limits the spend of all keys and members on that team. Keys with a team ID are checked against the team's budget. A member can also have their own budget inside the team, so a request can fail because the member's share is used up even when the team has money left.

## 76: How do you attribute cost to a feature inside one agent?

Put a tag on every call, such as the feature name or the step name, and store it with the usage numbers. Then you can group the spend by tag. This shows whether the search step or the summary step is the expensive part.

## 77: What metadata should go with each model call?

Send the tenant ID, user ID, run ID, step number and feature name. Some gateways accept these as headers or metadata fields, and you can also store them in your own log. Keep personal data out of metadata you send to third parties.

## 78: How do you handle a request that is over the budget?

Decide the behavior before you need it. You can refuse the request with a clear message, switch to a cheaper model, cut the context to a smaller size or queue the job for a later window. Pick one per plan and log the choice.

## 79: How do you test a cost limit?

Write a test that runs a fake model with a fixed usage number and checks that the run stops at the limit. Use a mock that returns tool calls forever, so the loop never ends on its own. Run the test in CI so a change to the loop cannot remove the cap.

```js
import { test } from "node:test";
import assert from "node:assert/strict";

test("loop stops at the step cap", async () => {
  let calls = 0;
  const fakeModel = async () => {
    calls += 1;
    return {
      toolCalls: [{ name: "search", args: {} }],
      usage: { input_tokens: 100, output_tokens: 10 },
    };
  };
  await runAgent({ model: fakeModel, maxSteps: 5 });
  assert.equal(calls, 5);
});
```

`runAgent` here stands for your own loop function, which must accept the model and a `maxSteps` value.

## 80: Why should a cost limit be enforced on the server?

A limit in the browser can be changed or skipped by the user. The check must run in your backend, next to the API key. Pass the user's identity to the server, and let the server decide the budget and stop the run.

## 81: How do you pass a budget to a background job?

Store the budget and the spent amount in the job record, not only in memory. Each worker reads the record before it runs a step, and the job stops when the budget is used up. This keeps the limit correct when the job restarts or runs on another machine.

## 82: How do you handle a retry loop with a budget?

Count retries as spend and give each retry a budget share. Use exponential backoff with a maximum number of attempts. Do not retry on errors that will not change, such as a bad request, because each retry costs money only if the model ran.

## 83: What is an idempotency issue in agent cost control?

If a run is retried after a timeout, the work may run twice and bill twice. Use an idempotency key for the job so the same request does not run twice. Store the result so the retry can return it without a new model call.

## 84: How do you control costs for a long conversation?

Set a token budget for the history. When the history passes the limit, summarize the oldest turns and keep the recent turns in full. Keep the system prompt and the tool list fixed so the cache can still help.

## 85: What is a sliding window of messages?

A sliding window keeps only the last N messages in the prompt. It is simple and cheap, but it drops early facts the agent may still need. Many systems combine a window with a short summary of the older part.

## 86: How do you keep tool definitions small?

Each tool definition is sent on every call. Keep the descriptions short and the schemas simple. Group rarely used tools behind one tool that lists them, so the model does not see every definition on every turn.

## 87: What is a cost guardrail for web search tools?

A web search tool can return many pages, and each page adds input tokens. Limit the number of results, cut each page to the part that matches, and cap the number of searches per run. Log the search count so you can see when a task calls search too often.

## 88: How do you limit the output length of an agent?

Set `max_tokens` to a sensible value for each step type, so a summary step cannot write a long essay. Ask for short answers in the prompt, and check the stop reason. If the stop reason is max tokens, the output was cut, so handle that case in code.

## 89: What is the stop reason max_tokens used for in cost control?

It tells you the model was cut off by the output limit. It is a sign that the limit was too small for the task or the prompt asked for too much. Track how often it happens for each step, because a cut answer often leads to a retry that costs more.

## 90: How does extended thinking affect cost?

Thinking tokens count as output and can be many times the size of the visible answer. A budget for thinking tokens limits how much the model reasons. Turn on thinking only for steps that need it, and measure the output token count before and after.

## 91: How do you find the most expensive runs?

Query your cost log by run ID and sort by total cost. Look at the top 1 percent of runs. Often a few runs with long tool outputs or loops cause most of the spend, and fixing those gives the biggest savings.

## 92: What is a cost dashboard for an agent product?

It shows spend per day, per model, per feature, per tenant and per run. It also shows the cache hit rate, the average turns per run and the rate of stops by budget or turn limit. These numbers show both the bill and the health of the agent.

## 93: What is a cache hit rate?

It is the share of input tokens that were read from the cache, compared with all input tokens. A low rate means the prefix changes too often or the calls are too far apart for the cache to stay warm. Track it per feature.

## 94: How do you warm a prompt cache?

Send one cheap request with the same prefix before a batch of real requests. The first call writes the cache and the later calls read it. Warming helps when a burst of traffic would otherwise pay the write cost on many calls at the same time.

## 95: Does a cache write cost more than a normal input token?

For some providers a cache write is billed a little above the normal input rate, and a cache read is billed well below it. That is why a cache only pays off when the same prefix is reused several times. Check the current rates for your model before you assume a saving.

## 96: How do you handle budgets for multiple agents working together?

Give each agent a share of the run budget, or give the whole run one budget that all agents draw from. Subagent spend counts toward the parent run in the Claude Agent SDK's `total_cost_usd`. Without a shared budget, each agent can spend the full amount on its own.

## 97: What is a step budget in a planner and executor setup?

A planner model creates a plan, and an executor model runs each step. You set a maximum number of steps for the plan and a budget for each executor call. If the planner keeps adding steps, the cap stops the plan from growing forever.

## 98: How should an agent report a budget stop to the user?

Say what was done, what was not done and that the run stopped because of a limit. Offer to continue with a higher limit or a smaller task. Do not show an internal error code without this context.

## 99: How do you resume a run that stopped at the budget?

Save the messages, the tool results and the spend so far. A resumed run starts from the saved state and gets a new budget. Remember that the new budget should count only the new spend, as the Claude Agent SDK does when it resumes a session.

## 100: What is a cost review process for a new agent feature?

Before launch, measure the average and worst case cost per task on a test set. Set a budget and a turn cap based on those numbers. After launch, review the dashboard weekly and adjust the limits when the usage changes.

# Advanced Questions (101-150)

## 101: How do you enforce a budget correctly across many parallel workers?

Use an atomic counter in a shared store such as Redis or a SQL row with a conditional update. Reserve the estimated cost before the call, then settle the reservation with the real cost. A read-check-write sequence without atomicity lets parallel workers all pass the check and overspend together.

## 102: Why is an estimate needed before a call if the real cost is known only after?

The real cost depends on the output length, which you cannot know before the model answers. An estimate uses the input token count and a max output value, so the worst case is reserved. After the call you release the difference. The reserve must be an upper bound, or the cap can be broken.

## 103: How do you choose the reservation amount?

Use input tokens plus `max_tokens` at the output price for a single call. For a whole run, use the per-step reservation times the number of steps left under the turn cap. Too large a reservation blocks valid work, and too small a one lets the run overspend.

## 104: What happens if the process crashes after the call but before the settle step?

The reservation stays counted, so the budget looks more used than it is. Use a TTL or a sweeper that settles or expires old reservations. Record the provider's request ID so you can reconcile with the bill later.

## 105: How do you reconcile your cost log with the provider bill?

Compare your totals per day and per model with the provider's usage export or billing API. Differences come from cache pricing, batch discounts, rounding and calls that were not logged. Keep the price table versioned so you can recompute old totals after a price change.

## 106: Why version the price table?

Prices change, and a number in the log should match the price that applied when the call ran. If you recompute old runs with new prices, the totals change and the audit trail is lost. Store the price version with each record, or store the cost in the record at the time of the call.

## 107: How do you handle a provider that does not return usage for a stream?

Some streaming responses send usage only at the end, and an early stop can skip it. In that case, count the tokens yourself with the provider's tokenizer or count endpoint and mark the record as estimated. Keep the estimated flag so reports can show the share of estimated spend.

## 108: What is the cost of a subagent in a multi-agent design?

Every subagent call is a model call with its own input and output. A subagent that gets the full parent context pays for that context again, so the cost can multiply. Pass only the data the subagent needs, and set its own turn and budget cap.

## 109: How do you design budget inheritance for nested agents?

Each child run gets a budget that is at most the parent's remaining budget. When the child finishes, its actual spend is subtracted from the parent. Use a budget object passed down the call tree, so no child can exceed the cap of the top-level task.

## 110: Why can a child budget exceed the parent budget if you do not check it?

A child might set its own limit without reading the parent's remaining amount. Then the children can spend more in total than the parent allowed. Always pass the remaining budget down, and never a fresh full budget.

## 111: How does a gateway like LiteLLM help with cost control at scale?

It centralizes keys, budgets, rate limits, routing and logs. Many apps can share one gateway, and each gets its own virtual key with a limit. The gateway also routes to fallback providers, so a provider outage does not cause retry storms that waste budget.

## 112: What are the risks of a gateway in the middle of your agent calls?

The gateway adds a point of failure and latency. If its budget database is slow, every request may wait. Decide whether the gateway fails open or fails closed when its store is down, and test that case.

## 113: What does fail open mean for a budget check?

Fail open means that if the budget check cannot run, the request is allowed. This keeps the product working but can overspend during an outage. Fail closed refuses requests when the check fails. Choose based on the cost of a wrong refusal versus the cost of an overspend.

## 114: How do you cap spend across many tenants on a shared key?

A shared key gives no per-tenant limit by itself. You need a counter per tenant in your own store, or a virtual key per tenant at the gateway. Without it, one tenant can use the whole shared budget and push the others into rate limits.

## 115: What is fair sharing of a budget between tenants?

A fair policy gives each tenant a guaranteed share and lets idle capacity go to tenants that need it. This can use a token bucket for each tenant plus a shared pool. The design must avoid starving small tenants when one large tenant runs many jobs.

## 116: How do you prioritize jobs when the budget is almost used up?

Tag each job with a priority, such as interactive user requests above batch jobs. When the budget passes a threshold, the queue stops low priority work and keeps a reserve for high priority work. Log every paused job so the owner can see why it did not finish.

## 117: What is a circuit breaker for an agent?

A circuit breaker stops calls to a model or tool after a number of failures in a short time. For cost, it also stops the agent when spend per minute goes over a fixed rate. It resets after a cool-down, and a human can reset it earlier.

## 118: How do you detect a cost anomaly?

Compare the current spend rate with a baseline for the same feature, such as the same hour last week. Alert when the rate is several times the baseline for a few minutes. Anomaly alerts catch runaway loops that a fixed daily limit would catch only at the end of the day.

## 119: What is a cost per successful task metric?

It is the total spend divided by the number of tasks that completed correctly. A cheap agent that fails often can cost more per success than a dearer one that works the first time. This metric shows whether a cost cut hurt quality.

## 120: How do you measure the effect of a prompt change on cost?

Run the eval set with the old and new prompts and compare the input tokens, output tokens, turns per task and the success rate. A shorter prompt can still cost more if it causes more turns. Make the eval report cost as a column next to quality.

## 121: How do you test for cost regressions in CI?

Store a baseline of tokens and turns per eval case. Fail the build if the mean cost rises by more than a set percentage without an approved change. Use a fixed model version and a fixed fixture set, so the numbers are stable between runs.

## 122: Why does a fixed model version matter for cost tests?

A model alias can point to a new model with different prices and different token counts. The same prompt can then cost more even though your code did not change. Pin the model version in tests and in production when the provider allows it.

## 123: How can tokenizer changes affect your budget?

A new tokenizer can produce more tokens for the same text, which raises input and output counts. Your reservation and price model must be updated when the tokenizer changes. Compare token counts for a fixed sample each time you change the model.

## 124: How do you use a count endpoint for a precise reservation?

Call the provider's token counting endpoint with the same messages and tools before the real call. You get the exact input count, which tightens the reservation. The count call may have its own cost or rate limit, so use it only for large requests.

## 125: What is a batch-aware budget?

Batch jobs use a different price and a different timeline. Reserve their budget against the batch price, and settle when the batch ends, not when you submit it. Count the batch as in progress until its results are read or it expires.

## 126: How do you handle cached input tokens in a budget model?

Use the separate cache read and cache write counts from the usage object, each with its own rate. If you treat all input as fresh, the estimate is too high and blocks valid work. If you forget cache writes, the estimate is too low and the budget leaks.

## 127: What happens to a cache when the same prompt is used by two tenants?

Provider caches are scoped to the account or organization, not shared across customers. Your own response cache is different: if you cache answers, you must include the tenant and user in the key. Otherwise one tenant can read another tenant's answer.

## 128: What is a semantic cache and what risks does it add?

A semantic cache returns a stored answer when a new question is close to an old one, based on embeddings. It can cut model calls a lot, but a near match can return the wrong answer. Set a high similarity threshold, scope the cache per tenant and expire entries.

## 129: How do you enforce a per-request timeout that also limits cost?

Set a timeout on each model call and on the whole run. A call that times out may still have generated tokens and billed them, so log the partial usage when the SDK gives it. Use an abort signal to stop streaming early and keep the cost bounded.

## 130: How do you stop a run that is waiting for a human?

A paused run still holds its state and may hold a reservation. Set a time limit on the pause and release the reservation when it expires. Model calls do not run while paused, so the cost of waiting is storage, not tokens, unless the run resumes with a long context.

## 131: What is a compaction policy with a cost goal?

It sets when to summarize, how long the summary may be and which messages are always kept. The goal is a fixed input size per turn, so the cost of each turn stays flat. Test the policy on long tasks, because a bad summary can cause more turns.

## 132: How do you compare summarization and truncation for cost?

Truncation is cheap and drops old facts. Summarization keeps facts but costs a model call to produce the summary, and that call has its own tokens. Choose by how often the old facts matter, and measure the total cost including the summary calls.

## 133: What is prompt compression and when is it useful?

Prompt compression removes low value words from long context before sending it. It can cut input tokens for retrieved documents. It can also drop details the model needed, so test answer quality on the compressed input.

## 134: How should retrieval affect the cost of an agent?

Each retrieved chunk adds input tokens on every later turn if it stays in the history. Retrieve fewer chunks, rerank them and keep only the used ones in later turns. A retrieval step that returns ten large chunks can cost more than the model answer itself.

## 135: How do you handle a model that is cheaper but slower?

A slow model holds the run longer, which can add timeouts and retries. Compare cost per successful task and the 95th percentile latency together. A cheap model that doubles the wall time may still be a bad choice for an interactive feature.

## 136: What is a fallback chain for cost and reliability?

A fallback chain tries the primary model, then a backup provider or model when the primary fails. Each step has its own budget and timeout. Without these limits, a failing primary can make every request run through the whole chain and multiply the spend.

## 137: How do you avoid retry storms that multiply cost?

Use a retry limit, exponential backoff with jitter, and a shared circuit breaker. Retry only on errors that are likely to clear, such as rate limits and timeouts. When many workers retry together, the spend and the load grow at the same time.

## 138: How do you account for the cost of a failed tool call?

A failed tool call may still feed its error back to the model, which costs a model call. Count the tool error and the next turn as one unit of cost in the run. Limit how many errors a single tool can return before the agent must stop or change plan.

## 139: What is an SLO for agent cost?

It is a target for the cost of a task, such as the 90th percentile of cost per completed task under a fixed amount. You alert when the measured value breaks the target over a time window. SLOs turn cost into a number the team can watch, like latency.

## 140: How do you run an incident response for a cost spike?

First stop the spend by lowering the budget or disabling the feature flag. Then find the affected tenants and runs from the cost log. After the stop, fix the loop, add a test and review the alert thresholds so the next spike is caught sooner.

## 141: What data should a runaway loop postmortem include?

Include the run IDs, the total spend, the turn count, the repeated tool call, the stop reason and the time to detection. Add the change that caused it and the test that will catch it next time. Compare the cost with the daily budget to see whether the cap worked.

## 142: How do you protect against prompt injection that causes extra spend?

A tool result or web page can contain text that tells the agent to keep searching or call an expensive tool. Treat tool output as data, cap the number of tool calls, and stop when a budget is reached even if the model asks to go on. The budget check must be outside the model.

## 143: Why must budget checks live outside the model?

A model cannot reliably count its own spend or follow a budget rule when the text tells it otherwise. The budget check belongs in code that runs before each call and after each response. The code decides, not the prompt.

## 144: How do you design the state of a budgeted agent for recovery?

Store the run's messages, tool results, reservation, spend and step count in a durable store after each step. A worker that crashes can reload the state and continue without repeating paid work. Mark a step as done only after its result is saved.

## 145: What is idempotent settlement?

Settling a reservation twice must not charge twice. Record the settled amount with the request ID and ignore a repeat for the same ID. This matters when a webhook, a retry or a worker restart runs the settle step more than once.

## 146: How do you protect a budget store from being the bottleneck?

Use a fast in-memory or Redis counter for the hot path, and write the totals to a database in batches. Accept a small lag between the counter and the log, and use a hard cap that is a bit below the real limit. Test the store under the peak request rate.

## 147: What is the trade-off between a strict and a loose budget?

A strict budget blocks valid work and frustrates users, but it protects the bill. A loose budget lets users finish tasks and risks overspend. Pick the rule per plan and per feature, and show the user what is left when it matters.

## 148: How do you design a cost-aware agent API for the front end?

Return the run ID, the spend so far, the limit and the status in each response. Let the client show a progress bar and stop the run with an explicit cancel call. Do not trust the client to enforce the limit, but use the data to explain the stop.

## 149: How do you tune a turn cap for a task type?

Measure the turns used by successful runs on a test set. Set the cap a bit above the 99th percentile for successful runs, so normal work is not cut. Lower the cap for simple tasks and raise it only with a reason in the code.

## 150: What is a complete cost control design for a production agent?

Use a per-run turn cap and budget, a per-user and per-tenant budget with atomic reservations, a gateway with virtual keys, tagged usage logs with a versioned price table, prompt caching on stable prefixes, batch jobs for offline work, model routing by step, tool result limits and context compaction. Add alerts on spend rate, a dashboard for cost per successful task and tests that fail when the cost of an eval case grows.
