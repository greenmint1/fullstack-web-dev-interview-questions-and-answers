# Reasoning Models and Extended Thinking Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about reasoning models and extended thinking, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers use the Anthropic Messages API (the `thinking` parameter, `thinking` and `redacted_thinking` blocks, and signatures) and the OpenAI Responses API (`reasoning.effort` and `reasoning.summary`). Parameter names and model lists change often, so check the provider's current docs before you ship code.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a reasoning model?](#1-what-is-a-reasoning-model)
- [2: What is extended thinking?](#2-what-is-extended-thinking)
- [3: How is a reasoning model different from a regular chat model?](#3-how-is-a-reasoning-model-different-from-a-regular-chat-model)
- [4: What is chain of thought?](#4-what-is-chain-of-thought)
- [5: Do you still need to ask a reasoning model to think step by step?](#5-do-you-still-need-to-ask-a-reasoning-model-to-think-step-by-step)
- [6: What are thinking tokens?](#6-what-are-thinking-tokens)
- [7: How do you turn on extended thinking in the Anthropic Messages API?](#7-how-do-you-turn-on-extended-thinking-in-the-anthropic-messages-api)
- [8: What does budget_tokens mean?](#8-what-does-budget_tokens-mean)
- [9: What is the minimum value for budget_tokens?](#9-what-is-the-minimum-value-for-budget_tokens)
- [10: How does budget_tokens relate to max_tokens?](#10-how-does-budget_tokens-relate-to-max_tokens)
- [11: What is the thinking content block?](#11-what-is-the-thinking-content-block)
- [12: What is a signature on a thinking block?](#12-what-is-a-signature-on-a-thinking-block)
- [13: What is a redacted thinking block?](#13-what-is-a-redacted-thinking-block)
- [14: Can you read all of the model's thinking in the response?](#14-can-you-read-all-of-the-models-thinking-in-the-response)
- [15: Does a reasoning model always give a better answer?](#15-does-a-reasoning-model-always-give-a-better-answer)
- [16: What is the reasoning effort parameter in OpenAI reasoning models?](#16-what-is-the-reasoning-effort-parameter-in-openai-reasoning-models)
- [17: How do you set reasoning effort in the OpenAI Responses API?](#17-how-do-you-set-reasoning-effort-in-the-openai-responses-api)
- [18: What does reasoning.summary do in OpenAI?](#18-what-does-reasoningsummary-do-in-openai)
- [19: Where do you find reasoning output in a Responses API result?](#19-where-do-you-find-reasoning-output-in-a-responses-api-result)
- [20: What is the difference between thinking budget and reasoning effort?](#20-what-is-the-difference-between-thinking-budget-and-reasoning-effort)
- [21: Are reasoning tokens included in the usage numbers?](#21-are-reasoning-tokens-included-in-the-usage-numbers)
- [22: Why might a reasoning request take a long time?](#22-why-might-a-reasoning-request-take-a-long-time)
- [23: What is streaming in extended thinking?](#23-what-is-streaming-in-extended-thinking)
- [24: What event types appear when you stream a thinking response?](#24-what-event-types-appear-when-you-stream-a-thinking-response)
- [25: Why does extended thinking require a temperature of 1?](#25-why-does-extended-thinking-require-a-temperature-of-1)
- [26: What does max_output_tokens cover in the OpenAI Responses API?](#26-what-does-max_output_tokens-cover-in-the-openai-responses-api)
- [27: What is the difference between the Responses API and Chat Completions for reasoning models?](#27-what-is-the-difference-between-the-responses-api-and-chat-completions-for-reasoning-models)
- [28: What does the store option do for reasoning requests?](#28-what-does-the-store-option-do-for-reasoning-requests)
- [29: What is encrypted reasoning content?](#29-what-is-encrypted-reasoning-content)
- [30: What is previous_response_id used for?](#30-what-is-previous_response_id-used-for)
- [31: What happens if you forget to send back thinking blocks in Anthropic tool use?](#31-what-happens-if-you-forget-to-send-back-thinking-blocks-in-anthropic-tool-use)
- [32: When should you use a reasoning model instead of a fast model?](#32-when-should-you-use-a-reasoning-model-instead-of-a-fast-model)
- [33: What is test-time compute?](#33-what-is-test-time-compute)
- [34: What does "adaptive" thinking mean in the Anthropic API?](#34-what-does-adaptive-thinking-mean-in-the-anthropic-api)
- [35: How do you turn off thinking for a request in the Anthropic API?](#35-how-do-you-turn-off-thinking-for-a-request-in-the-anthropic-api)
- [36: What is the difference between a reasoning summary and raw reasoning?](#36-what-is-the-difference-between-a-reasoning-summary-and-raw-reasoning)
- [37: Why do providers hide raw reasoning?](#37-why-do-providers-hide-raw-reasoning)
- [38: Is a thinking block the same as a text block?](#38-is-a-thinking-block-the-same-as-a-text-block)
- [39: How do you read only the final answer from an Anthropic response?](#39-how-do-you-read-only-the-final-answer-from-an-anthropic-response)
- [40: How do you read only the final answer from an OpenAI response?](#40-how-do-you-read-only-the-final-answer-from-an-openai-response)
- [41: What are reasoning models good at?](#41-what-are-reasoning-models-good-at)
- [42: What are reasoning models weaker at?](#42-what-are-reasoning-models-weaker-at)
- [43: What is a token budget in practical terms?](#43-what-is-a-token-budget-in-practical-terms)
- [44: How does thinking affect the cost of a request?](#44-how-does-thinking-affect-the-cost-of-a-request)
- [45: Where do you find how many thinking tokens a request used?](#45-where-do-you-find-how-many-thinking-tokens-a-request-used)
- [46: What is the difference between input tokens and reasoning tokens?](#46-what-is-the-difference-between-input-tokens-and-reasoning-tokens)
- [47: Can a reasoning model call tools?](#47-can-a-reasoning-model-call-tools)
- [48: Why does a reasoning model sometimes give a short answer to a hard question?](#48-why-does-a-reasoning-model-sometimes-give-a-short-answer-to-a-hard-question)
- [49: What is the stop reason when a reasoning response runs out of tokens?](#49-what-is-the-stop-reason-when-a-reasoning-response-runs-out-of-tokens)
- [50: What is a reasoning item in the OpenAI Responses API?](#50-what-is-a-reasoning-item-in-the-openai-responses-api)

### Moderate Questions (51-100)

- [51: How do you pick a good budget_tokens value?](#51-how-do-you-pick-a-good-budget_tokens-value)
- [52: What goes wrong if budget_tokens is set too low?](#52-what-goes-wrong-if-budget_tokens-is-set-too-low)
- [53: How do you pass a thinking response back into a multi-turn conversation?](#53-how-do-you-pass-a-thinking-response-back-into-a-multi-turn-conversation)
- [54: Why must thinking blocks be sent back unchanged?](#54-why-must-thinking-blocks-be-sent-back-unchanged)
- [55: Do thinking blocks from earlier turns count toward the context window?](#55-do-thinking-blocks-from-earlier-turns-count-toward-the-context-window)
- [56: How do thinking blocks work with tool use in Anthropic?](#56-how-do-thinking-blocks-work-with-tool-use-in-anthropic)
- [57: What is interleaved thinking?](#57-what-is-interleaved-thinking)
- [58: How do you enable interleaved thinking in the Anthropic API?](#58-how-do-you-enable-interleaved-thinking-in-the-anthropic-api)
- [59: Why can the budget be larger than max_tokens with interleaved thinking?](#59-why-can-the-budget-be-larger-than-max_tokens-with-interleaved-thinking)
- [60: How do you stream an extended thinking response in Node.js?](#60-how-do-you-stream-an-extended-thinking-response-in-nodejs)
- [61: What error do you get when budget_tokens is below the minimum?](#61-what-error-do-you-get-when-budget_tokens-is-below-the-minimum)
- [62: How do you handle a response that stopped at max_tokens while thinking?](#62-how-do-you-handle-a-response-that-stopped-at-max_tokens-while-thinking)
- [63: Why does the Node SDK sometimes ask you to stream a request?](#63-why-does-the-node-sdk-sometimes-ask-you-to-stream-a-request)
- [64: How do you set a timeout for a reasoning request in Node.js?](#64-how-do-you-set-a-timeout-for-a-reasoning-request-in-nodejs)
- [65: How do you decide between a reasoning model and a regular model per request?](#65-how-do-you-decide-between-a-reasoning-model-and-a-regular-model-per-request)
- [66: What is an evaluation set, and why does it matter for reasoning models?](#66-what-is-an-evaluation-set-and-why-does-it-matter-for-reasoning-models)
- [67: How do you compare two effort levels fairly?](#67-how-do-you-compare-two-effort-levels-fairly)
- [68: How do you limit the cost of a reasoning feature?](#68-how-do-you-limit-the-cost-of-a-reasoning-feature)
- [69: How do you log thinking safely?](#69-how-do-you-log-thinking-safely)
- [70: Can user data show up in the thinking text?](#70-can-user-data-show-up-in-the-thinking-text)
- [71: How should you write prompts for reasoning models?](#71-how-should-you-write-prompts-for-reasoning-models)
- [72: Does a system prompt work differently with reasoning models?](#72-does-a-system-prompt-work-differently-with-reasoning-models)
- [73: How do you get structured JSON from a reasoning model?](#73-how-do-you-get-structured-json-from-a-reasoning-model)
- [74: How do you use reasoning effort with the OpenAI Responses API and tools?](#74-how-do-you-use-reasoning-effort-with-the-openai-responses-api-and-tools)
- [75: What is self-verification in reasoning models?](#75-what-is-self-verification-in-reasoning-models)
- [76: What is best of N sampling with a reasoning model?](#76-what-is-best-of-n-sampling-with-a-reasoning-model)
- [77: What is majority voting with reasoning models?](#77-what-is-majority-voting-with-reasoning-models)
- [78: How do you use a verifier model with a reasoning model?](#78-how-do-you-use-a-verifier-model-with-a-reasoning-model)
- [79: How do you test generated code from a reasoning model?](#79-how-do-you-test-generated-code-from-a-reasoning-model)
- [80: What is a repair loop?](#80-what-is-a-repair-loop)
- [81: How do you pass tool results to a reasoning model in a loop?](#81-how-do-you-pass-tool-results-to-a-reasoning-model-in-a-loop)
- [82: Why do you need a maximum step count in an agent loop with thinking?](#82-why-do-you-need-a-maximum-step-count-in-an-agent-loop-with-thinking)
- [83: How do you handle a rate limit error on a long reasoning request?](#83-how-do-you-handle-a-rate-limit-error-on-a-long-reasoning-request)
- [84: Does the SDK retry failed requests on its own?](#84-does-the-sdk-retry-failed-requests-on-its-own)
- [85: How do you cache reasoning results?](#85-how-do-you-cache-reasoning-results)
- [86: Can you use prompt caching with reasoning requests?](#86-can-you-use-prompt-caching-with-reasoning-requests)
- [87: How do you show progress to users during a long reasoning request?](#87-how-do-you-show-progress-to-users-during-a-long-reasoning-request)
- [88: How do you show a reasoning summary in a UI?](#88-how-do-you-show-a-reasoning-summary-in-a-ui)
- [89: What should you do if the summary is missing?](#89-what-should-you-do-if-the-summary-is-missing)
- [90: How do you compare two reasoning models?](#90-how-do-you-compare-two-reasoning-models)
- [91: What is a regression test for a prompt that uses thinking?](#91-what-is-a-regression-test-for-a-prompt-that-uses-thinking)
- [92: How do you use a judge model to grade reasoning answers?](#92-how-do-you-use-a-judge-model-to-grade-reasoning-answers)
- [93: Should a judge model use thinking too?](#93-should-a-judge-model-use-thinking-too)
- [94: How do you deal with a model that thinks too long on easy questions?](#94-how-do-you-deal-with-a-model-that-thinks-too-long-on-easy-questions)
- [95: What is a multi-step plan in a reasoning workflow?](#95-what-is-a-multi-step-plan-in-a-reasoning-workflow)
- [96: How do you pass context between steps in a multi-step workflow?](#96-how-do-you-pass-context-between-steps-in-a-multi-step-workflow)
- [97: How does a reasoning model handle ambiguous instructions?](#97-how-does-a-reasoning-model-handle-ambiguous-instructions)
- [98: How do you handle a question that the model cannot answer?](#98-how-do-you-handle-a-question-that-the-model-cannot-answer)
- [99: Why is an accuracy gain from thinking sometimes small?](#99-why-is-an-accuracy-gain-from-thinking-sometimes-small)
- [100: What are the most common mistakes when using extended thinking in an app?](#100-what-are-the-most-common-mistakes-when-using-extended-thinking-in-an-app)

### Advanced Questions (101-150)

- [101: How are reasoning models trained?](#101-how-are-reasoning-models-trained)
- [102: What is test-time scaling?](#102-what-is-test-time-scaling)
- [103: Why does reasoning length not always map to better accuracy?](#103-why-does-reasoning-length-not-always-map-to-better-accuracy)
- [104: What is the risk of a faithfulness gap in chain of thought?](#104-what-is-the-risk-of-a-faithfulness-gap-in-chain-of-thought)
- [105: How do researchers monitor chain of thought?](#105-how-do-researchers-monitor-chain-of-thought)
- [106: What is reward hacking in reasoning models?](#106-what-is-reward-hacking-in-reasoning-models)
- [107: How does the signature on thinking blocks protect the reasoning?](#107-how-does-the-signature-on-thinking-blocks-protect-the-reasoning)
- [108: Why are redacted thinking blocks needed?](#108-why-are-redacted-thinking-blocks-needed)
- [109: How does interleaved thinking change the model's computation across tool calls?](#109-how-does-interleaved-thinking-change-the-models-computation-across-tool-calls)
- [110: How does context window management work for long reasoning agents?](#110-how-does-context-window-management-work-for-long-reasoning-agents)
- [111: What are the trade-offs of keeping reasoning items across turns?](#111-what-are-the-trade-offs-of-keeping-reasoning-items-across-turns)
- [112: How do you design a stateless Responses API flow with encrypted reasoning?](#112-how-do-you-design-a-stateless-responses-api-flow-with-encrypted-reasoning)
- [113: Why does the stateless flow matter for data retention?](#113-why-does-the-stateless-flow-matter-for-data-retention)
- [114: What happens to latency when you use a long reasoning chain?](#114-what-happens-to-latency-when-you-use-a-long-reasoning-chain)
- [115: How do you measure time to first visible token for a reasoning request?](#115-how-do-you-measure-time-to-first-visible-token-for-a-reasoning-request)
- [116: How do you model the cost of a reasoning feature before launch?](#116-how-do-you-model-the-cost-of-a-reasoning-feature-before-launch)
- [117: How should a system scale reasoning requests under a token rate limit?](#117-how-should-a-system-scale-reasoning-requests-under-a-token-rate-limit)
- [118: What is a background or asynchronous mode for long reasoning jobs?](#118-what-is-a-background-or-asynchronous-mode-for-long-reasoning-jobs)
- [119: How does a process reward model differ from an outcome reward model?](#119-how-does-a-process-reward-model-differ-from-an-outcome-reward-model)
- [120: What is tree search over reasoning paths?](#120-what-is-tree-search-over-reasoning-paths)
- [121: What is a good way to guard against prompt injection in reasoning agents?](#121-what-is-a-good-way-to-guard-against-prompt-injection-in-reasoning-agents)
- [122: Can the reasoning text leak secrets from the prompt?](#122-can-the-reasoning-text-leak-secrets-from-the-prompt)
- [123: How does distillation relate to reasoning models?](#123-how-does-distillation-relate-to-reasoning-models)
- [124: What is the difference between a reasoning trace and a rationale in training data?](#124-what-is-the-difference-between-a-reasoning-trace-and-a-rationale-in-training-data)
- [125: How do you detect a degenerate reasoning loop?](#125-how-do-you-detect-a-degenerate-reasoning-loop)
- [126: How do you choose between a fixed budget and adaptive thinking in production?](#126-how-do-you-choose-between-a-fixed-budget-and-adaptive-thinking-in-production)
- [127: What is the tail latency problem with reasoning models?](#127-what-is-the-tail-latency-problem-with-reasoning-models)
- [128: How do you handle a request that is cut off by a timeout?](#128-how-do-you-handle-a-request-that-is-cut-off-by-a-timeout)
- [129: What is the role of the effort setting in a cost aware router?](#129-what-is-the-role-of-the-effort-setting-in-a-cost-aware-router)
- [130: How do you detect when a model update changes reasoning behavior?](#130-how-do-you-detect-when-a-model-update-changes-reasoning-behavior)
- [131: Why does pinning a model version matter for reasoning features?](#131-why-does-pinning-a-model-version-matter-for-reasoning-features)
- [132: What is the difference between effort and budget in terms of control?](#132-what-is-the-difference-between-effort-and-budget-in-terms-of-control)
- [133: How do you design an API for a reasoning feature in your own backend?](#133-how-do-you-design-an-api-for-a-reasoning-feature-in-your-own-backend)
- [134: What security concerns apply to exposing reasoning summaries to end users?](#134-what-security-concerns-apply-to-exposing-reasoning-summaries-to-end-users)
- [135: How do you handle tool outputs that contain instructions when the model is reasoning?](#135-how-do-you-handle-tool-outputs-that-contain-instructions-when-the-model-is-reasoning)
- [136: How does a reasoning model fit into a multi-agent system?](#136-how-does-a-reasoning-model-fit-into-a-multi-agent-system)
- [137: What is a common failure mode of multi-agent reasoning systems?](#137-what-is-a-common-failure-mode-of-multi-agent-reasoning-systems)
- [138: How do you evaluate a reasoning agent end to end?](#138-how-do-you-evaluate-a-reasoning-agent-end-to-end)
- [139: What is a good way to store eval results for reasoning models?](#139-what-is-a-good-way-to-store-eval-results-for-reasoning-models)
- [140: Why is it hard to compare reasoning benchmarks fairly?](#140-why-is-it-hard-to-compare-reasoning-benchmarks-fairly)
- [141: What is benchmark contamination and why does it matter here?](#141-what-is-benchmark-contamination-and-why-does-it-matter-here)
- [142: How would you explain the value of reasoning to a product manager?](#142-how-would-you-explain-the-value-of-reasoning-to-a-product-manager)
- [143: How does a long reasoning answer affect the user interface design?](#143-how-does-a-long-reasoning-answer-affect-the-user-interface-design)
- [144: How do you handle a conflict between the reasoning and the required output format?](#144-how-do-you-handle-a-conflict-between-the-reasoning-and-the-required-output-format)
- [145: What does it mean that thinking is billed but not always shown?](#145-what-does-it-mean-that-thinking-is-billed-but-not-always-shown)
- [146: What is the risk of relying on summaries for audit logs?](#146-what-is-the-risk-of-relying-on-summaries-for-audit-logs)
- [147: How do you decide whether to keep thinking blocks in long chat histories?](#147-how-do-you-decide-whether-to-keep-thinking-blocks-in-long-chat-histories)
- [148: What does a good incident review look like for a reasoning feature failure?](#148-what-does-a-good-incident-review-look-like-for-a-reasoning-feature-failure)
- [149: How would you design a regression suite for thinking settings?](#149-how-would-you-design-a-regression-suite-for-thinking-settings)
- [150: When should you not use extended thinking at all?](#150-when-should-you-not-use-extended-thinking-at-all)

---

# Easy Questions (1-50)

## 1: What is a reasoning model?

A reasoning model is a language model that spends extra compute on working through a problem before it writes the final answer. It produces internal reasoning tokens that the user usually does not read in full. This makes it better at math, coding, logic and multi-step planning than a model that answers in one pass.

## 2: What is extended thinking?

Extended thinking is a mode in which a model such as Claude can reason in a separate thinking phase before it replies. The developer turns it on with a request parameter and sets how much thinking the model may use. The response then contains thinking content next to the normal text content.

## 3: How is a reasoning model different from a regular chat model?

A regular chat model starts writing the answer right away, token by token. A reasoning model first generates a chain of reasoning, then writes the answer based on it. The main trade-off is that reasoning costs more tokens and more time, so it helps most on hard tasks and adds little on simple ones.

## 4: What is chain of thought?

Chain of thought is the step-by-step reasoning a model writes before the final answer. Breaking a problem into steps often improves accuracy on math and logic tasks. Reasoning models do this step-by-step work by default, in a hidden or summarized form, instead of relying on the user to ask for it in the prompt.

## 5: Do you still need to ask a reasoning model to think step by step?

Usually no. Reasoning models already reason before they answer, so adding "think step by step" to the prompt often adds cost and gives little benefit. It is better to state the goal, the constraints and the output format clearly.

## 6: What are thinking tokens?

Thinking tokens are the tokens a model generates while it reasons before the final answer. They are part of the output that the provider bills, even when the user never sees them as text. In a usage report they are counted as output tokens or as a separate reasoning token count, depending on the API.

## 7: How do you turn on extended thinking in the Anthropic Messages API?

You add a `thinking` object to the request body. For a fixed budget, set `type` to `"enabled"` and `budget_tokens` to a number. The example below sends a math question with a 10,000 token thinking budget.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-sonnet-4-5",
  max_tokens: 16000,
  thinking: { type: "enabled", budget_tokens: 10000 },
  messages: [
    {
      role: "user",
      content: "How many prime numbers are there between 100 and 200?",
    },
  ],
});

for (const block of response.content) {
  if (block.type === "thinking") console.log("thinking:", block.thinking);
  if (block.type === "text") console.log("answer:", block.text);
}
```

## 8: What does budget_tokens mean?

`budget_tokens` is the maximum number of tokens the model may use for its internal thinking. It is a limit on thinking, not a target, so the model may use less. A bigger budget allows deeper reasoning on hard tasks but costs more and takes longer.

## 9: What is the minimum value for budget_tokens?

The minimum value for `budget_tokens` in Anthropic extended thinking is 1,024 tokens. The API rejects smaller values with a validation error. Set a budget that is large enough for the model to finish its reasoning on the task.

## 10: How does budget_tokens relate to max_tokens?

`max_tokens` is the total output limit for the response, and thinking tokens count against it. The budget must be less than `max_tokens`, so the model still has room for the visible answer. If you set `max_tokens` too low, the model can run out of room after thinking and return a short or empty answer.

## 11: What is the thinking content block?

A thinking content block is an entry in the response `content` array with `type` set to `"thinking"`. It has a `thinking` field with the reasoning text and a `signature` field. The `text` blocks after it hold the final answer.

## 12: What is a signature on a thinking block?

A signature is an opaque string that the API attaches to each thinking block. It lets the API verify that the thinking was produced by the model and was not changed. When you send the conversation back for the next turn, you must return the thinking blocks with their signatures intact.

## 13: What is a redacted thinking block?

A redacted thinking block has `type` set to `"redacted_thinking"`. The safety system encrypted its thinking content, so the readable text is not available. You still have to send it back unchanged in later turns so the model can keep its reasoning context.

## 14: Can you read all of the model's thinking in the response?

Not always. On some Claude 4 class models the API returns a summary of the full thinking, not the complete raw reasoning. Some thinking can also come back as redacted blocks. Treat the thinking text as useful debug information, not as a complete and exact copy of the model's internal process.

## 15: Does a reasoning model always give a better answer?

No. Reasoning models do better on tasks that need several steps, such as math, planning, code debugging and hard analysis. On simple tasks such as translation, short summaries and classification, they add cost and latency without a clear gain.

## 16: What is the reasoning effort parameter in OpenAI reasoning models?

The `reasoning.effort` parameter tells the model how much reasoning to do before it answers. Common values are `"low"`, `"medium"` and `"high"`, and some models also accept `"minimal"`. Higher effort usually gives better answers and uses more reasoning tokens.

## 17: How do you set reasoning effort in the OpenAI Responses API?

You pass a `reasoning` object with an `effort` field to `client.responses.create`. The example below sets the effort to `"low"` for a simple task. The model name is a placeholder, so use a current reasoning model from the models page.

```js
import OpenAI from "openai";

const client = new OpenAI();

const response = await client.responses.create({
  model: "REASONING_MODEL_NAME",
  reasoning: { effort: "low" },
  input: "Convert 72 degrees Fahrenheit to Celsius.",
});

console.log(response.output_text);
```

## 18: What does reasoning.summary do in OpenAI?

The `reasoning.summary` option asks the API to return a short summary of the reasoning in the response. Supported values include `"auto"`, `"concise"` and `"detailed"`. The raw reasoning is not returned, only the summary, and the summary is not always present.

## 19: Where do you find reasoning output in a Responses API result?

The response `output` array contains items of type `"reasoning"` next to the `"message"` items. A reasoning item can hold a `summary` array when you asked for one. The final text is available through `response.output_text`.

## 20: What is the difference between thinking budget and reasoning effort?

A thinking budget is a token limit you set in tokens, as in Anthropic's `budget_tokens`. Reasoning effort is a relative level such as low, medium or high, as in OpenAI's `reasoning.effort`. The budget is exact, while effort is a hint that the model maps to its own amount of reasoning.

## 21: Are reasoning tokens included in the usage numbers?

Yes. Providers count thinking or reasoning tokens in the output usage, so they show up in the bill. OpenAI reports them in a `reasoning_tokens` detail under output token details, and Anthropic counts thinking inside the output token usage.

## 22: Why might a reasoning request take a long time?

The model generates all of its thinking tokens before the visible answer starts, so the total time grows with the length of the reasoning. A larger budget or a higher effort setting makes the wait longer. Streaming helps the user see progress, but it does not make the reasoning itself faster.

## 23: What is streaming in extended thinking?

Streaming sends the response as it is generated, as a series of events. With extended thinking the events include thinking deltas for the reasoning text, followed by text deltas for the answer. Streaming lets the app show progress while the model is still thinking.

## 24: What event types appear when you stream a thinking response?

The Anthropic stream sends `content_block_start` and `content_block_delta` events. A thinking block receives `thinking_delta` events with text, and a `signature_delta` event carries the signature before the block ends. A text block receives `text_delta` events.

## 25: Why does extended thinking require a temperature of 1?

Anthropic requires the temperature to be 1 when extended thinking is on. Other sampling settings such as a custom temperature are not allowed in that mode. If you need a different temperature, turn thinking off for that request.

## 26: What does max_output_tokens cover in the OpenAI Responses API?

`max_output_tokens` sets the upper limit for all output tokens in the response, and reasoning tokens count against it. If the limit is hit during reasoning, the response ends with an incomplete status and little or no visible text. Set it higher for reasoning models than you would for a regular chat model.

## 27: What is the difference between the Responses API and Chat Completions for reasoning models?

The Responses API is OpenAI's newer endpoint. It keeps reasoning items across turns and returns them as structured output items, which helps with reasoning context in multi-turn work. Chat Completions also accepts a `reasoning_effort` field, but the Responses API gives access to reasoning summaries and encrypted reasoning items in a more direct way.

## 28: What does the store option do for reasoning requests?

The `store` option controls whether OpenAI keeps the response on the server so you can continue it later. When you set `store` to `false`, you cannot use `previous_response_id` to continue the conversation. In that case you must send the reasoning items back yourself if you want the reasoning context to carry over.

## 29: What is encrypted reasoning content?

Encrypted reasoning content is an encrypted form of the reasoning tokens that OpenAI can return in a reasoning item. You ask for it with the `include` option `"reasoning.encrypted_content"`. You can send it back in a later request to keep reasoning context without storing the response on the server.

## 30: What is previous_response_id used for?

`previous_response_id` links a new Responses API request to an earlier response that is stored on the server. The model then gets the earlier conversation, including its reasoning items, without you resending them. It is a shortcut for multi-turn chats when storage is allowed.

## 31: What happens if you forget to send back thinking blocks in Anthropic tool use?

The request can fail with a validation error, or the model loses its reasoning context. When extended thinking is on, the assistant turn that called a tool must start with its thinking block. The safe rule is to copy the whole assistant content array from the response into the next request.

## 32: When should you use a reasoning model instead of a fast model?

Use a reasoning model for tasks where a wrong answer is costly and the task has several steps, such as code review, a math proof or a plan with many constraints. Use a fast, cheaper model for high-volume tasks such as tagging, extraction or simple chat. Many systems use both and route each request to the right one.

## 33: What is test-time compute?

Test-time compute means spending more computation while the model answers, instead of making the model bigger or training it longer. Extended thinking and reasoning effort are ways to control it. More test-time compute usually improves hard tasks, with diminishing returns.

## 34: What does "adaptive" thinking mean in the Anthropic API?

Adaptive thinking lets the model decide, on each request, whether to think and how much. In the Anthropic API it is set with `thinking: { type: "adaptive" }` on the models that support it. The developer does not set a fixed `budget_tokens` value in that mode.

## 35: How do you turn off thinking for a request in the Anthropic API?

On models where thinking is optional, you set `thinking: { type: "disabled" }` or leave out the `thinking` object. The model then answers without an extended thinking phase. This is useful for simple requests that do not need reasoning.

## 36: What is the difference between a reasoning summary and raw reasoning?

Raw reasoning is the full internal reasoning text that the model produced. A summary is a shorter version that the provider writes from the raw reasoning. Providers often return only summaries, so you should not rely on the raw reasoning being visible.

## 37: Why do providers hide raw reasoning?

Providers hide raw reasoning for safety, to protect their models from being copied, and because raw reasoning can contain unfiltered text. A summary gives the user insight into the process without exposing every step. The exact policy depends on the provider and the model.

## 38: Is a thinking block the same as a text block?

No. A thinking block holds reasoning text that is not the answer to show the user. A text block holds the final reply. Your UI usually shows text blocks to users, and it may show thinking blocks only in a debug or "show reasoning" panel.

## 39: How do you read only the final answer from an Anthropic response?

Loop over `response.content` and pick the blocks with `type` equal to `"text"`. Join their `text` fields in order. Skip the thinking and redacted thinking blocks.

```js
function getAnswerText(response) {
  return response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("");
}
```

## 40: How do you read only the final answer from an OpenAI response?

Use `response.output_text`, which the SDK builds from the message items in the output. Reasoning items are not included in that string. If you need the reasoning summary, look at the items whose type is `"reasoning"` instead.

## 41: What are reasoning models good at?

They are good at math, logic puzzles, multi-step code changes, debugging across several files, planning and checking their own work. They also handle tasks with many constraints better than fast models. The gain shows most when the task has one clear right answer that needs several steps to reach.

## 42: What are reasoning models weaker at?

They are slower and more expensive, so they are a poor fit for real-time chat or high-volume jobs. They can also overthink simple questions. For tasks such as creative writing or quick rewrites, a regular model is often just as good.

## 43: What is a token budget in practical terms?

A token budget is the total number of tokens you allow for one request, such as thinking plus answer. It sets a ceiling on cost and time for that request. Teams often set one budget per task type, such as a larger one for code review and a smaller one for tagging.

## 44: How does thinking affect the cost of a request?

Thinking tokens are billed as output tokens at the output price. A request with a 10,000 token thinking budget may use far more output tokens than a request with the same visible answer and no thinking. Always read the usage numbers from the response when you estimate cost.

## 45: Where do you find how many thinking tokens a request used?

In the Anthropic response, the `usage` object reports `output_tokens`, which includes thinking. In the OpenAI response, `usage.output_tokens_details.reasoning_tokens` reports the reasoning share. Log these fields to track cost per feature.

```js
const response = await client.responses.create({
  model: "REASONING_MODEL_NAME",
  reasoning: { effort: "medium" },
  input: "Find the bug in this function: ...",
});

console.log(
  "reasoning tokens:",
  response.usage.output_tokens_details.reasoning_tokens,
);
```

## 46: What is the difference between input tokens and reasoning tokens?

Input tokens are the tokens you send, such as the prompt, the history and the tool results. Reasoning tokens are tokens the model generates while it thinks, which count as output. Input is billed at the input price and reasoning at the output price, which is usually higher.

## 47: Can a reasoning model call tools?

Yes. Anthropic models with extended thinking can call tools, and the thinking happens before the tool call and between tool results. OpenAI reasoning models also support function calling through the Responses API. You must pass the tool results back in the next request with the reasoning context kept intact.

## 48: Why does a reasoning model sometimes give a short answer to a hard question?

The model may have used most of its budget or output limit on thinking. When the limit is reached, the visible answer is cut off or very short. Check the stop reason and the usage numbers, then raise the budget or the output limit.

## 49: What is the stop reason when a reasoning response runs out of tokens?

In the Anthropic Messages API, a stop reason of `"max_tokens"` means the output limit was hit. In the OpenAI Responses API, the response status is `"incomplete"` and the incomplete details say the max output tokens limit was reached. Your code should handle both cases.

## 50: What is a reasoning item in the OpenAI Responses API?

A reasoning item is an output item with type `"reasoning"`. It holds the reasoning the model produced, possibly as a summary and possibly as encrypted content. You can send these items back as input in the next turn, which helps the model keep its earlier reasoning.

# Moderate Questions (51-100)

## 51: How do you pick a good budget_tokens value?

Start with a value around 4,000 to 10,000 tokens for hard tasks, and lower it for simple ones. Measure how many thinking tokens the model actually uses on a sample of real requests. Then set the budget a bit above the typical usage, so most requests finish while the cost stays under control.

## 52: What goes wrong if budget_tokens is set too low?

The model may stop its reasoning early and give a weaker answer on hard problems. You may see lower accuracy and more retries from the app. Check the thinking length on hard cases, because a budget that is too small looks like a model quality problem when it is really a budget problem.

## 53: How do you pass a thinking response back into a multi-turn conversation?

Append the whole assistant `content` array from the previous response to the messages list, then add the new user message. Do not rebuild the thinking blocks from their text, because the signature must match the original block. The example below shows a two turn chat.

```js
const messages = [{ role: "user", content: "Plan a 3 day trip to Lisbon." }];

const first = await client.messages.create({
  model: "claude-sonnet-4-5",
  max_tokens: 16000,
  thinking: { type: "enabled", budget_tokens: 8000 },
  messages,
});

messages.push({ role: "assistant", content: first.content });
messages.push({ role: "user", content: "Make day 2 cheaper." });

const second = await client.messages.create({
  model: "claude-sonnet-4-5",
  max_tokens: 16000,
  thinking: { type: "enabled", budget_tokens: 8000 },
  messages,
});
```

## 54: Why must thinking blocks be sent back unchanged?

The signature is checked against the exact content of the thinking block. If you edit the text, trim it or drop the block, the API rejects the request or the model loses its reasoning chain. Treat thinking blocks as opaque data that you copy, not as text you can change.

## 55: Do thinking blocks from earlier turns count toward the context window?

In a normal multi-turn chat, the thinking from earlier turns is usually removed by the API before the next turn, but the rules have changed between models and between tool use and plain chat. Check the current docs for the model you use. Plan your context budget as if the thinking might count, to be safe.

## 56: How do thinking blocks work with tool use in Anthropic?

When the model calls a tool, its assistant turn includes the thinking block, the `tool_use` block and any text. You send the tool result back as a `tool_result` block in the next user message. The assistant content, including the thinking block, must come back unchanged in that next request.

```js
const toolResponse = await client.messages.create({
  model: "claude-sonnet-4-5",
  max_tokens: 16000,
  thinking: { type: "enabled", budget_tokens: 8000 },
  tools: [
    {
      name: "get_weather",
      description: "Get the weather for a city.",
      input_schema: {
        type: "object",
        properties: { city: { type: "string" } },
        required: ["city"],
      },
    },
  ],
  messages,
});

const toolUse = toolResponse.content.find((block) => block.type === "tool_use");

messages.push({ role: "assistant", content: toolResponse.content });
messages.push({
  role: "user",
  content: [
    {
      type: "tool_result",
      tool_use_id: toolUse.id,
      content: "18 C and sunny",
    },
  ],
});
```

## 57: What is interleaved thinking?

Interleaved thinking lets the model think again after it receives a tool result, within the same assistant turn. Without it, the model thinks once before the first tool call. With it, the model can reason about each tool result before it decides what to do next.

## 58: How do you enable interleaved thinking in the Anthropic API?

On the models that need it, you send the beta header `interleaved-thinking-2025-05-14` with the request. Newer models use adaptive thinking, which interleaves on its own, so the header is not needed there. Check the current docs for which models accept the header, because support changes by model.

## 59: Why can the budget be larger than max_tokens with interleaved thinking?

With interleaved thinking, the budget covers all thinking blocks in one assistant turn, including those between tool calls. That total can be larger than `max_tokens`, because `max_tokens` applies to each model call. Without interleaving, the budget must stay below `max_tokens`.

## 60: How do you stream an extended thinking response in Node.js?

Use `client.messages.stream` and listen for the thinking and text events. The helper gives you the final message when the stream ends. The example prints the reasoning as it arrives and then prints the answer.

```js
const stream = client.messages
  .stream({
    model: "claude-sonnet-4-5",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 8000 },
    messages: [{ role: "user", content: "Is 1001 a prime number?" }],
  })
  .on("text", (text) => process.stdout.write(text));

const finalMessage = await stream.finalMessage();
console.log(
  "\nblocks:",
  finalMessage.content.map((block) => block.type),
);
```

## 61: What error do you get when budget_tokens is below the minimum?

The API returns a 400 invalid request error that names the thinking budget. The SDK throws an error object with that status. Validate the budget in your own code before the call, so the error does not reach users.

## 62: How do you handle a response that stopped at max_tokens while thinking?

Check `response.stop_reason`. If it is `"max_tokens"`, the answer may be incomplete, so raise `max_tokens` and the budget and retry, or show a clear message to the user. Do not treat the partial text as a final answer without checking.

## 63: Why does the Node SDK sometimes ask you to stream a request?

The SDK refuses non-streaming requests that it expects to take a very long time, based on the `max_tokens` value. A large thinking budget with a large `max_tokens` can trigger that rule. Use `client.messages.stream` or `client.messages.create` with streaming for those requests.

## 64: How do you set a timeout for a reasoning request in Node.js?

Pass a `timeout` option when you create the client, or pass an `AbortController` signal to the request. Reasoning requests can take much longer than normal chat requests, so set the timeout from measured latency, not a default that is too short.

```js
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 120_000);

try {
  const response = await client.messages.create(
    {
      model: "claude-sonnet-4-5",
      max_tokens: 16000,
      thinking: { type: "enabled", budget_tokens: 8000 },
      messages: [{ role: "user", content: "Review this SQL query for bugs." }],
    },
    { signal: controller.signal },
  );
  console.log(response.stop_reason);
} finally {
  clearTimeout(timer);
}
```

## 65: How do you decide between a reasoning model and a regular model per request?

Route requests by task type, or by a cheap classifier that looks at the request. Send simple requests to a fast model and hard ones to a reasoning model. Measure the accuracy and the cost of both paths on a test set, then adjust the routing rule.

## 66: What is an evaluation set, and why does it matter for reasoning models?

An evaluation set is a fixed list of inputs with known good answers that you run after each change. For reasoning models, it shows whether a higher budget or effort actually improves answers. Without it, teams often pay for more thinking without any measured gain.

## 67: How do you compare two effort levels fairly?

Run the same test set at each effort level with the same prompt and model. Record accuracy, latency, and output and reasoning tokens for each run. Compare the cost per correct answer, not only the total cost.

## 68: How do you limit the cost of a reasoning feature?

Set a per request budget or effort that fits the task, cap `max_tokens`, and cache answers for repeated inputs. Also track spending per user or per feature, and add an alert when the average usage rises. Routing easy requests away from reasoning is often the biggest saving.

## 69: How do you log thinking safely?

Log token counts, stop reasons, latency and the final answer by default. Store thinking text only in a restricted debug store with a short retention time, because the text may contain sensitive user data copied into the reasoning. Never send thinking text to analytics tools that many people can read.

## 70: Can user data show up in the thinking text?

Yes. The model reasons over the whole prompt, so private details from the input can appear in its reasoning. Treat thinking text with the same care as the user input, and apply the same retention and access rules.

## 71: How should you write prompts for reasoning models?

State the goal, the inputs, the constraints and the required output format. Skip detailed step by step instructions, because the model already plans its own steps. Give examples only when the output format is hard to describe in words.

## 72: Does a system prompt work differently with reasoning models?

The system prompt still sets the role and the rules, and the model follows it. For reasoning models, keep the system prompt short and specific. Long lists of micro steps can conflict with the model's own plan and waste tokens.

## 73: How do you get structured JSON from a reasoning model?

Ask for JSON in the prompt, then validate the output with a schema library such as Zod in your Node.js code. If the provider supports structured outputs or a JSON schema option for the model, use it, because it guarantees the shape. Always handle a parse failure with a retry or a fallback.

```js
import { z } from "zod";

const Plan = z.object({
  steps: z.array(z.string()),
  risk: z.enum(["low", "medium", "high"]),
});

function parsePlan(text) {
  const result = Plan.safeParse(JSON.parse(text));
  if (!result.success) throw new Error("Invalid plan: " + result.error.message);
  return result.data;
}
```

## 74: How do you use reasoning effort with the OpenAI Responses API and tools?

Pass the `tools` array and the `reasoning` object in the same request. When the model calls a function, you run the function and send a `function_call_output` item back in the next request. Keep the reasoning items from the earlier response in the input so the model keeps its plan.

## 75: What is self-verification in reasoning models?

Self-verification means the model checks its own answer before it finishes. Reasoning models often do this inside their thinking. You can also ask for a verification step in the prompt, for example "check the answer against the constraints before you reply", which can help on tasks with clear rules.

## 76: What is best of N sampling with a reasoning model?

Best of N means you run the same task N times and pick the best answer. The pick can be done by a judge model, a test suite or a rule. It raises accuracy on tasks with a checkable result, but the cost grows in line with N.

## 77: What is majority voting with reasoning models?

Majority voting runs the same question several times and keeps the answer that appears most often. It works well when the answer is a short value, such as a number or a label. It does not help much for long free text, where answers rarely match exactly.

## 78: How do you use a verifier model with a reasoning model?

A verifier is a second model or a set of tests that checks the output of the first model. You send the answer and the original requirements to the verifier, and it returns pass or fail with a reason. If the answer fails, you retry with the reason in the prompt.

## 79: How do you test generated code from a reasoning model?

Run the code against a test suite inside a sandbox, then send any failing test output back to the model. Keep the sandbox isolated, because the generated code can do harmful things. Limit the number of repair rounds to control cost.

## 80: What is a repair loop?

A repair loop is a cycle in which the model produces an answer, a checker finds problems, and the model fixes them. You stop when the checker passes or when a round limit is reached. Reasoning models do well here because they can read the error and plan a targeted fix.

## 81: How do you pass tool results to a reasoning model in a loop?

Keep a list of messages, and after each tool call append the assistant content and the tool results. Stop when the model returns no tool call or when a step limit is reached. Put a hard limit on the loop so a bad tool response cannot run forever.

## 82: Why do you need a maximum step count in an agent loop with thinking?

Each step adds thinking and output tokens, so an agent can spend a large budget on one task. A step cap protects cost and latency. Log the step count and stop reason, so you can see which tasks hit the limit.

## 83: How do you handle a rate limit error on a long reasoning request?

Retry with exponential backoff and jitter, using the retry after header when the API sends one. Reasoning requests use more output tokens, so they can hit output token limits per minute even at a low request count. Plan the limits around tokens, not only requests.

## 84: Does the SDK retry failed requests on its own?

The official Anthropic and OpenAI Node SDKs have built in retries for some errors, such as connection errors and certain status codes. You can set a `maxRetries` option. Check the current SDK docs for the defaults, and do not add a second retry layer that multiplies the attempts.

## 85: How do you cache reasoning results?

Cache the final answer keyed by a hash of the model name, the effort or budget, the prompt and any tool results. Do not cache for requests that depend on the current time or on user state that can change. Set a time to live so stale answers expire.

```js
import { createHash } from "node:crypto";

const cache = new Map();

function cacheKey(model, budget, prompt) {
  return createHash("sha256")
    .update(`${model}|${budget}|${prompt}`)
    .digest("hex");
}

async function askCached(prompt) {
  const key = cacheKey("claude-sonnet-4-5", 8000, prompt);
  if (cache.has(key)) return cache.get(key);

  const response = await client.messages.create({
    model: "claude-sonnet-4-5",
    max_tokens: 16000,
    thinking: { type: "enabled", budget_tokens: 8000 },
    messages: [{ role: "user", content: prompt }],
  });
  const text = response.content.find((block) => block.type === "text").text;
  cache.set(key, text);
  return text;
}
```

## 86: Can you use prompt caching with reasoning requests?

Prompt caching lets the provider reuse the processed input prefix across requests, which lowers the input cost and time. It works for the stable parts of the prompt, such as a long system prompt or a document. Changes to the thinking settings can affect cache hits, so check the cache rules for the model you use.

## 87: How do you show progress to users during a long reasoning request?

Stream the response and show a status message while the thinking events arrive. You can show a generic message such as "Working on it" or a summary of the reasoning, if the provider gives one. Do not show raw thinking text to end users unless your product needs it.

## 88: How do you show a reasoning summary in a UI?

Read the summary text from the response or stream, and display it in a collapsible section. Label it as a summary, not the full reasoning. Test it with real prompts, because summaries can be empty or short for some requests.

## 89: What should you do if the summary is missing?

Handle the empty case in the UI. Do not show an error to the user, since a missing summary is normal for some models and requests. Log the rate of missing summaries so you can spot a model or setting problem.

## 90: How do you compare two reasoning models?

Run the same evaluation set on both, with the same prompt and tools, and record accuracy, latency and cost. Look at failures by category, not only the average score. Pick the model that meets your quality bar at the lowest cost per successful task.

## 91: What is a regression test for a prompt that uses thinking?

It is a test that runs a fixed set of inputs through the feature after each prompt or setting change, and checks the output against expected results. Use exact checks for structured output and a judge for free text. Run it in CI on each change, so a budget or prompt edit cannot silently lower quality.

## 92: How do you use a judge model to grade reasoning answers?

Give the judge the question, the reference answer and the candidate answer, and ask for a score with a short reason. Use a stronger model as the judge when you can, and check the judge against human labels on a sample. Judges can favor long answers, so include length checks.

## 93: Should a judge model use thinking too?

It can, when the grading task needs careful checking, such as math or code review. The extra cost is worth it only if the judge agrees with human graders more often. Test the judge with and without thinking before you choose.

## 94: How do you deal with a model that thinks too long on easy questions?

Lower the budget or effort, route easy requests to a non-reasoning path, or turn thinking off for that task type. You can also add a short instruction that asks for a direct answer when the question is simple. Measure the effect on accuracy before you ship the change.

## 95: What is a multi-step plan in a reasoning workflow?

A multi-step plan splits a big task into smaller calls, each with its own prompt and budget. For example, one call extracts facts, one call plans, and one call writes the answer. Smaller steps are easier to test and cheaper to retry than one huge call.

## 96: How do you pass context between steps in a multi-step workflow?

Pass only the outputs that the next step needs, such as a short plan or a list of facts, not the full thinking text. Keep the inputs short so each call stays cheap. Store intermediate results so a failed step can restart without repeating earlier steps.

## 97: How does a reasoning model handle ambiguous instructions?

It often reasons about possible readings and may pick the most likely one. It can also ask a clarifying question if the prompt tells it to. For production use, state the assumptions in the prompt, so the model does not have to guess.

## 98: How do you handle a question that the model cannot answer?

Tell the model in the prompt that it may say it does not know, and give it a clear format for that case. Check the output for the refusal format before you show it. Reasoning does not add knowledge, so a missing fact in the context stays missing.

## 99: Why is an accuracy gain from thinking sometimes small?

Thinking helps most when the task needs several steps. On simple recall questions or tasks where the model already knows the answer, thinking adds little. Check the gain on your task type before you pay for a high budget everywhere.

## 100: What are the most common mistakes when using extended thinking in an app?

Common mistakes include setting a budget below the minimum, forgetting to send thinking blocks back in tool use, setting `max_tokens` too low, editing thinking blocks, using reasoning for every request, and not logging token usage. Most of these are easy to check in code review and in tests.

# Advanced Questions (101-150)

## 101: How are reasoning models trained?

Reasoning models are trained with reinforcement learning on tasks that have a checkable result, such as math proofs and code tests. The model gets a reward when its final answer is right, which pushes it toward longer and more useful reasoning. The exact recipe is private for most providers, so answers should stay general.

## 102: What is test-time scaling?

Test-time scaling means the answer quality improves when the model is given more compute at inference time. This can come from longer thinking, more samples with a verifier, or search over possible reasoning paths. It gives a second scaling axis next to model size and training data.

## 103: Why does reasoning length not always map to better accuracy?

Past a point, extra thinking adds little and can add errors, because the model may second guess a correct answer or drift off track. Accuracy usually rises fast at first and then flattens. The right budget is found on your own evaluation data, not from a general rule.

## 104: What is the risk of a faithfulness gap in chain of thought?

The written reasoning may not match the real process that produced the answer. A model can state one reason and rely on another, or hide a shortcut. This means a reasoning trace is useful evidence but not a reliable audit log, so you should not treat it as proof of how the answer was made.

## 105: How do researchers monitor chain of thought?

They read reasoning traces with another model or with rules, looking for signs of reward hacking, unsafe plans or deception. The method works only if the model keeps its reasoning readable. Providers that hide raw reasoning limit this monitoring to summaries or to internal tools.

## 106: What is reward hacking in reasoning models?

Reward hacking is when the model finds a way to get a high score without solving the real task, such as special casing a test. It is a risk in reinforcement learning on code and math. Teams guard against it with held out tests, varied checks and monitoring of the reasoning.

## 107: How does the signature on thinking blocks protect the reasoning?

The signature is a cryptographic check tied to the content of the thinking block. It lets the API detect edits or forged thinking that was not made by the model. This keeps the reasoning context that the model sees on later turns consistent with what it actually produced.

## 108: Why are redacted thinking blocks needed?

They allow a provider to pass reasoning context to the next turn without exposing content that a safety system flagged. The block holds encrypted data, and the model can still use it on later calls. The app only needs to send it back unchanged.

## 109: How does interleaved thinking change the model's computation across tool calls?

It lets the model revise its plan after each tool result inside the same turn, instead of planning once. This can improve multi-step agent tasks where tool results change what to do next. The cost rises because the thinking budget covers all of the turn's reasoning.

## 110: How does context window management work for long reasoning agents?

Agents add thinking, tool calls and results to the context on each step, so the window fills fast. You can drop old tool results, summarize earlier steps, or keep only the reasoning items the API needs. Always keep the signed thinking blocks the API requires for the current tool loop.

## 111: What are the trade-offs of keeping reasoning items across turns?

Keeping them helps the model continue its plan, but it uses more input tokens and more context. Dropping them saves cost, but the model may repeat work or lose a thread of logic. Measure both on multi-turn tasks and choose per workflow.

## 112: How do you design a stateless Responses API flow with encrypted reasoning?

Set `store` to `false`, request `include: ["reasoning.encrypted_content"]`, and keep the output items in your own store. In each new turn, send the stored items back in the input, with the new user message after them. This avoids server side state, which helps with data retention rules.

```js
const first = await client.responses.create({
  model: "REASONING_MODEL_NAME",
  reasoning: { effort: "medium" },
  store: false,
  include: ["reasoning.encrypted_content"],
  input: [
    { role: "user", content: "Draft a migration plan for our users table." },
  ],
});

const history = [
  { role: "user", content: "Draft a migration plan for our users table." },
  ...first.output,
  { role: "user", content: "Add a rollback step." },
];

const second = await client.responses.create({
  model: "REASONING_MODEL_NAME",
  reasoning: { effort: "medium" },
  store: false,
  include: ["reasoning.encrypted_content"],
  input: history,
});
```

## 113: Why does the stateless flow matter for data retention?

With `store` set to `false`, OpenAI does not keep the full response on its servers after the request. You keep control of the stored items in your own database, and you can delete them on your schedule. Check the provider's current policy for the exact retention terms.

## 114: What happens to latency when you use a long reasoning chain?

Latency is roughly the time to first token after thinking plus the time to generate the answer. Long thinking delays the first visible text, which hurts the user experience in chat. Streaming, a lower effort and routing can reduce the wait.

## 115: How do you measure time to first visible token for a reasoning request?

Record the time when the request starts and the time of the first text delta event, not the first thinking event. Report the two numbers separately. This tells you the wait the user actually sees.

## 116: How do you model the cost of a reasoning feature before launch?

Estimate the average input tokens, the average thinking tokens and the average answer tokens for each task type. Multiply each by its price per million tokens, then add the cost of retries and verifier calls. Compare the total with the value the feature brings per user.

## 117: How should a system scale reasoning requests under a token rate limit?

Use a queue with a concurrency limit based on the output tokens per minute, not only the requests per minute. Give high priority work its own lane, and let batch work run in the spare capacity. Add backpressure, so the queue does not grow without bound during spikes.

## 118: What is a background or asynchronous mode for long reasoning jobs?

It is a mode where the provider runs the request in the background and you poll or wait for a result later. It suits jobs that take minutes, such as large code reviews. Check the current docs for the model and endpoint, because support differs by provider.

## 119: How does a process reward model differ from an outcome reward model?

An outcome reward model scores only the final answer. A process reward model scores each step of the reasoning. Process scores can guide search over reasoning paths, but they are harder to label and can be gamed.

## 120: What is tree search over reasoning paths?

Tree search explores several reasoning paths, scores each partial path, and expands the best ones. It can find solutions that a single chain misses. It costs much more compute, so it is used mainly for hard math and planning tasks with a clear score.

## 121: What is a good way to guard against prompt injection in reasoning agents?

Treat tool results and retrieved text as untrusted data, and keep the instructions in the system prompt. Limit which tools the model can call, and require a check or user approval for risky actions. Reasoning can help the model notice suspicious instructions, but it is not a complete defense.

## 122: Can the reasoning text leak secrets from the prompt?

Yes, the model may repeat private details in its reasoning or summary. You should keep secrets out of the prompt when you can, and filter the output for known secret patterns before you show or store it. Summaries and logs need the same controls as the answer.

## 123: How does distillation relate to reasoning models?

Distillation trains a smaller model on the outputs or traces of a larger reasoning model. The smaller model learns some of the reasoning behavior at lower cost. Providers and labs may limit the use of their outputs for training, so check the terms before you do this.

## 124: What is the difference between a reasoning trace and a rationale in training data?

A reasoning trace is the model's own step by step process, often long and messy. A rationale is a short explanation written by a person or a model, often clean and short. Traces teach process, while rationales teach a clear format, and the choice affects the quality of a distilled model.

## 125: How do you detect a degenerate reasoning loop?

Watch for runs that hit the budget without a final answer, or outputs that repeat the same phrase many times. You can cap the budget, detect repeated text in the summary, and retry with a different effort or prompt. Log these cases, since they often point to an unclear prompt.

## 126: How do you choose between a fixed budget and adaptive thinking in production?

A fixed budget gives a hard cap on thinking cost, which helps with budgeting and rate limits. Adaptive thinking lets the model spend less on easy requests and more on hard ones, which can cut average cost. Test both on your evaluation set and compare the tail latency as well as the average.

## 127: What is the tail latency problem with reasoning models?

A small share of requests can take far longer than the median, because the model reasons for a long time on hard or confusing inputs. The p99 latency can be many times the average. Set a budget cap and a timeout, so one slow request cannot hold a worker for minutes.

## 128: How do you handle a request that is cut off by a timeout?

Abort the request, log the input size and budget, and return a fallback such as a faster model or a polite retry message. Do not retry blindly with the same settings, because the same request will likely time out again. Lower the budget or split the task on retry.

## 129: What is the role of the effort setting in a cost aware router?

The router can pick an effort level from the request, such as low for short inputs and high for long inputs with many constraints. This adds a small routing cost but keeps the average spend low. Track the accuracy by effort level to confirm the routing rule still holds.

## 130: How do you detect when a model update changes reasoning behavior?

Run a fixed evaluation set and a set of canary prompts after each model version change. Compare accuracy, token usage, stop reasons and latency with the previous baseline. Pin the model version in production when you need stable behavior.

## 131: Why does pinning a model version matter for reasoning features?

Reasoning behavior can shift between versions, which changes both quality and cost. A new version may use more thinking tokens for the same prompt. Pinning keeps the outputs and the bill predictable until you test and accept the new version.

## 132: What is the difference between effort and budget in terms of control?

A budget is a direct cap that the API enforces on thinking tokens. Effort is a hint that the model maps to its own internal policy, so the exact token use is less predictable. Use a budget when you need strict cost control, and effort when you want the provider to tune the reasoning amount.

## 133: How do you design an API for a reasoning feature in your own backend?

Expose a task level setting, such as fast, standard and deep, rather than raw budget numbers. Map each level to a model, budget and timeout in one config file. This lets you tune the mapping without changing the client code.

## 134: What security concerns apply to exposing reasoning summaries to end users?

Summaries can reveal system prompt details, internal tool names or private data from other users in the context. Review what goes into the prompt before you show any summary. Filter the summary, and do not show it for requests that touch sensitive data.

## 135: How do you handle tool outputs that contain instructions when the model is reasoning?

Wrap tool outputs in clearly labeled data blocks, and tell the model in the system prompt that instructions inside tool results are not commands. Strip or flag suspicious text before the call. Keep the most sensitive tools behind a separate approval step.

## 136: How does a reasoning model fit into a multi-agent system?

A planner model can split a task into parts and send each part to a worker model with its own budget. A reasoning model suits the planner, while cheaper models can run the workers. Pass short, structured messages between agents to keep the context small and the cost predictable.

## 137: What is a common failure mode of multi-agent reasoning systems?

Agents can loop, repeat each other's work, or disagree without a way to settle it. A reasoning model may also overthink and call too many tools. Use step limits, a shared task state, and a final check by one agent that owns the answer.

## 138: How do you evaluate a reasoning agent end to end?

Use a task suite with clear success checks, such as a passing test, a correct database state or a correct final answer. Record the number of steps, tool calls, tokens and time for each run. Review failed runs by category, since a single average score hides the cause.

## 139: What is a good way to store eval results for reasoning models?

Store each run with the model version, budget, effort, prompt version, input id, output, token counts and the grader result. Keep the data in a table or a file that you can query. This lets you trace a quality change to the change that caused it.

## 140: Why is it hard to compare reasoning benchmarks fairly?

Scores depend on the budget, the effort, the tools allowed and the number of samples. Two reports may use different settings and look very different. Compare results only when the settings match, and record the settings with every number.

## 141: What is benchmark contamination and why does it matter here?

Contamination means the test questions appeared in the training data, so the score is too high. Reasoning models trained on math and code data can look better than they are on public benchmarks. Use fresh or private test sets for decisions that matter.

## 142: How would you explain the value of reasoning to a product manager?

Reasoning trades speed and cost for accuracy on hard tasks. Show a measured accuracy gain on the real task, the extra cost per request, and the added wait time. Let the product choice follow those numbers, not the model's reputation.

## 143: How does a long reasoning answer affect the user interface design?

Users need a clear loading state and a way to cancel. Long waits need progress hints, and results should appear in steps when streaming is available. Make it easy to retry with a different setting when the first answer is weak.

## 144: How do you handle a conflict between the reasoning and the required output format?

Put the format rules in the system prompt, and validate the output in code. If the model's reasoning is correct but the format is wrong, a second cheap formatting call can fix it. Do not ask the reasoning model to format and reason in a single long step when a simple parser can do it.

## 145: What does it mean that thinking is billed but not always shown?

The provider charges for all thinking tokens, including the ones you cannot read. Your bill can be much bigger than the visible text suggests. Always base the cost estimate on the usage numbers, not on the length of the visible answer.

## 146: What is the risk of relying on summaries for audit logs?

Summaries are written by the provider and may leave out details, so they are not a complete record of the reasoning. An audit that needs the reasoning should use the answer, the inputs, the tool calls and the logged usage. Be clear in the audit policy about what the summary can and cannot prove.

## 147: How do you decide whether to keep thinking blocks in long chat histories?

Keep the signed blocks that the API needs for the current tool loop, and drop older turns when the context gets full. Check the current docs for what the API ignores in past turns for your model. Test the chat with long histories to confirm that answers stay consistent.

## 148: What does a good incident review look like for a reasoning feature failure?

It records the request, the model version, the budget, the stop reason, the latency and the output. It finds the root cause, such as a budget that was too low or a tool change, and adds a test that would catch it. It also updates the routing or the config so the same failure cannot repeat unnoticed.

## 149: How would you design a regression suite for thinking settings?

Include cases for each task type, edge cases like very long inputs, and cases where thinking must be sent back with tool results. Assert on structure, stop reason, token ranges and the final answer. Run it on every change to the model, budget or prompt.

## 150: When should you not use extended thinking at all?

Skip it for real-time chat with strict latency targets, high volume simple classification, text transforms, and tasks where the answer is a known lookup. Also skip it when the cost per request cannot be justified by a measured accuracy gain. A fast model with a clear prompt is often the better choice.
