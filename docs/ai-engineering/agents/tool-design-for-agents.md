# Tool Design for Agents Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about designing tools for AI agents: 50 easy, 50 moderate and 50 advanced. The answers target the Anthropic Messages API (`tools`, `input_schema`, `tool_use` and `tool_result` blocks, `is_error`, `strict`, `input_examples`), OpenAI function calling in the Responses API with `strict` mode, the Vercel AI SDK `tool()` helper (the `inputSchema` form used in AI SDK 5 and later), and the Model Context Protocol (MCP) tools spec for tool results and annotations. Code examples use JavaScript and Node.js, with TypeScript shown where the types matter.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a tool in an AI agent?](#1-what-is-a-tool-in-an-ai-agent)
- [2: What happens during one tool call?](#2-what-happens-during-one-tool-call)
- [3: Why does the tool name matter?](#3-why-does-the-tool-name-matter)
- [4: Why does the tool description matter so much?](#4-why-does-the-tool-description-matter-so-much)
- [5: What should a tool description cover?](#5-what-should-a-tool-description-cover)
- [6: What is JSON Schema and why do tool definitions use it?](#6-what-is-json-schema-and-why-do-tool-definitions-use-it)
- [7: What is input_schema in an Anthropic tool definition?](#7-what-is-input_schema-in-an-anthropic-tool-definition)
- [8: What is the parameters field in an OpenAI function tool?](#8-what-is-the-parameters-field-in-an-openai-function-tool)
- [9: What does required do in a JSON Schema?](#9-what-does-required-do-in-a-json-schema)
- [10: What is the difference between a parameter description and a tool description?](#10-what-is-the-difference-between-a-parameter-description-and-a-tool-description)
- [11: How do you limit a parameter to a fixed set of values?](#11-how-do-you-limit-a-parameter-to-a-fixed-set-of-values)
- [12: What is Zod and how does it relate to tool schemas?](#12-what-is-zod-and-how-does-it-relate-to-tool-schemas)
- [13: What does additionalProperties do?](#13-what-does-additionalproperties-do)
- [14: What is strict mode in OpenAI function calling?](#14-what-is-strict-mode-in-openai-function-calling)
- [15: What does strict do in an Anthropic tool definition?](#15-what-does-strict-do-in-an-anthropic-tool-definition)
- [16: What is a tool_use block?](#16-what-is-a-tool_use-block)
- [17: What is a tool_result block?](#17-what-is-a-tool_result-block)
- [18: What does is_error do in a tool_result?](#18-what-does-is_error-do-in-a-tool_result)
- [19: Why should every tool_use block get a tool_result?](#19-why-should-every-tool_use-block-get-a-tool_result)
- [20: What naming style should tools use?](#20-what-naming-style-should-tools-use)
- [21: Why should tool names start with a verb?](#21-why-should-tool-names-start-with-a-verb)
- [22: How should you name tools when several services are connected?](#22-how-should-you-name-tools-when-several-services-are-connected)
- [23: How should you describe an optional parameter?](#23-how-should-you-describe-an-optional-parameter)
- [24: Why should you avoid generic parameter names like data or input?](#24-why-should-you-avoid-generic-parameter-names-like-data-or-input)
- [25: What is the Vercel AI SDK tool() helper?](#25-what-is-the-vercel-ai-sdk-tool-helper)
- [26: What does inputSchema do in the AI SDK tool() helper?](#26-what-does-inputschema-do-in-the-ai-sdk-tool-helper)
- [27: What should the execute function return?](#27-what-should-the-execute-function-return)
- [28: What are MCP tools?](#28-what-are-mcp-tools)
- [29: What is the inputSchema of an MCP tool?](#29-what-is-the-inputschema-of-an-mcp-tool)
- [30: What are MCP tool annotations?](#30-what-are-mcp-tool-annotations)
- [31: What does readOnlyHint mean?](#31-what-does-readonlyhint-mean)
- [32: What is the agent loop?](#32-what-is-the-agent-loop)
- [33: What does stop_reason of tool_use mean?](#33-what-does-stop_reason-of-tool_use-mean)
- [34: Why should tool results be serialized carefully?](#34-why-should-tool-results-be-serialized-carefully)
- [35: Why do tool definitions cost tokens?](#35-why-do-tool-definitions-cost-tokens)
- [36: Why can too many tools be a problem?](#36-why-can-too-many-tools-be-a-problem)
- [37: Why is an enum better than free text for some inputs?](#37-why-is-an-enum-better-than-free-text-for-some-inputs)
- [38: What is the format keyword in JSON Schema?](#38-what-is-the-format-keyword-in-json-schema)
- [39: Does a default value in a schema change the model's behavior?](#39-does-a-default-value-in-a-schema-change-the-models-behavior)
- [40: What is pagination in a tool?](#40-what-is-pagination-in-a-tool)
- [41: What does a limit parameter do?](#41-what-does-a-limit-parameter-do)
- [42: Why should a tool return only the fields the agent needs?](#42-why-should-a-tool-return-only-the-fields-the-agent-needs)
- [43: What is idempotency?](#43-what-is-idempotency)
- [44: What is the difference between a read tool and a write tool?](#44-what-is-the-difference-between-a-read-tool-and-a-write-tool)
- [45: What are input_examples in an Anthropic tool?](#45-what-are-input_examples-in-an-anthropic-tool)
- [46: What does disable_parallel_tool_use do?](#46-what-does-disable_parallel_tool_use-do)
- [47: What is a parallel tool call?](#47-what-is-a-parallel-tool-call)
- [48: Why check the input in your code if the model already follows the schema?](#48-why-check-the-input-in-your-code-if-the-model-already-follows-the-schema)
- [49: What is a tool eval?](#49-what-is-a-tool-eval)
- [50: Why should you test tool design with evals and not only unit tests?](#50-why-should-you-test-tool-design-with-evals-and-not-only-unit-tests)

### Moderate Questions (51-100)

- [51: How do you write a description that tells the model when not to use a tool?](#51-how-do-you-write-a-description-that-tells-the-model-when-not-to-use-a-tool)
- [52: What is the trade-off between many small tools and one bigger tool?](#52-what-is-the-trade-off-between-many-small-tools-and-one-bigger-tool)
- [53: How do you consolidate tools with an action parameter safely?](#53-how-do-you-consolidate-tools-with-an-action-parameter-safely)
- [54: Should a tool take a name or an ID as input?](#54-should-a-tool-take-a-name-or-an-id-as-input)
- [55: Why should tools return stable identifiers?](#55-why-should-tools-return-stable-identifiers)
- [56: How should cursor-based pagination look for an agent?](#56-how-should-cursor-based-pagination-look-for-an-agent)
- [57: When is offset pagination a poor choice for agents?](#57-when-is-offset-pagination-a-poor-choice-for-agents)
- [58: How do you truncate a large tool response?](#58-how-do-you-truncate-a-large-tool-response)
- [59: What is a two-step design where a summary comes first?](#59-what-is-a-two-step-design-where-a-summary-comes-first)
- [60: What is a response_format or detail_level parameter?](#60-what-is-a-response_format-or-detail_level-parameter)
- [61: What should an error message from a tool include?](#61-what-should-an-error-message-from-a-tool-include)
- [62: How do you write an error message that suggests a fix?](#62-how-do-you-write-an-error-message-that-suggests-a-fix)
- [63: When should a tool return an error result instead of throwing?](#63-when-should-a-tool-return-an-error-result-instead-of-throwing)
- [64: How does MCP report a tool execution error?](#64-how-does-mcp-report-a-tool-execution-error)
- [65: What are the default values for MCP tool annotation hints?](#65-what-are-the-default-values-for-mcp-tool-annotation-hints)
- [66: How do idempotency keys help with write tools?](#66-how-do-idempotency-keys-help-with-write-tools)
- [67: Why do agents retry tool calls, and what should a tool do about it?](#67-why-do-agents-retry-tool-calls-and-what-should-a-tool-do-about-it)
- [68: When should a destructive tool ask for human approval?](#68-when-should-a-destructive-tool-ask-for-human-approval)
- [69: How many tools is too many for one request?](#69-how-many-tools-is-too-many-for-one-request)
- [70: What is tool search or deferred loading?](#70-what-is-tool-search-or-deferred-loading)
- [71: How do you name tools from several MCP servers so they do not clash?](#71-how-do-you-name-tools-from-several-mcp-servers-so-they-do-not-clash)
- [72: How should your code answer several parallel tool calls?](#72-how-should-your-code-answer-several-parallel-tool-calls)
- [73: How does tool_choice change tool design?](#73-how-does-tool_choice-change-tool-design)
- [74: What does OpenAI strict mode require from a schema?](#74-what-does-openai-strict-mode-require-from-a-schema)
- [75: How do you handle an optional field in strict mode?](#75-how-do-you-handle-an-optional-field-in-strict-mode)
- [76: How do you convert a Zod schema for OpenAI or Anthropic?](#76-how-do-you-convert-a-zod-schema-for-openai-or-anthropic)
- [77: Why put a description on every parameter?](#77-why-put-a-description-on-every-parameter)
- [78: Why should you avoid deep oneOf or anyOf unions in tool inputs?](#78-why-should-you-avoid-deep-oneof-or-anyof-unions-in-tool-inputs)
- [79: Why validate inputs on the server even when strict mode is on?](#79-why-validate-inputs-on-the-server-even-when-strict-mode-is-on)
- [80: How should you handle an argument that fails validation?](#80-how-should-you-handle-an-argument-that-fails-validation)
- [81: How should a timeout inside a tool be reported?](#81-how-should-a-timeout-inside-a-tool-be-reported)
- [82: Should tool results be plain text or JSON?](#82-should-tool-results-be-plain-text-or-json)
- [83: Can a tool return images or documents?](#83-can-a-tool-return-images-or-documents)
- [84: What is prompt injection through tool results?](#84-what-is-prompt-injection-through-tool-results)
- [85: How do authentication and secrets fit into tool design?](#85-how-do-authentication-and-secrets-fit-into-tool-design)
- [86: How do you budget tokens for tool output?](#86-how-do-you-budget-tokens-for-tool-output)
- [87: How should dates and times be passed to a tool?](#87-how-should-dates-and-times-be-passed-to-a-tool)
- [88: Why put units in parameter names?](#88-why-put-units-in-parameter-names)
- [89: How do you change a tool's schema without breaking agents?](#89-how-do-you-change-a-tools-schema-without-breaking-agents)
- [90: How do you deprecate a tool that agents still use?](#90-how-do-you-deprecate-a-tool-that-agents-still-use)
- [91: What should you log for each tool call?](#91-what-should-you-log-for-each-tool-call)
- [92: How do you write a tool eval test case?](#92-how-do-you-write-a-tool-eval-test-case)
- [93: What metrics should a tool eval report?](#93-what-metrics-should-a-tool-eval-report)
- [94: When should you use an LLM judge in a tool eval, and when should you use code checks?](#94-when-should-you-use-an-llm-judge-in-a-tool-eval-and-when-should-you-use-code-checks)
- [95: How do you test tools that call external APIs?](#95-how-do-you-test-tools-that-call-external-apis)
- [96: What is a schema snapshot test?](#96-what-is-a-schema-snapshot-test)
- [97: How do you test the error paths of a tool?](#97-how-do-you-test-the-error-paths-of-a-tool)
- [98: When do input examples help the most?](#98-when-do-input-examples-help-the-most)
- [99: What should the agent do when a request is ambiguous?](#99-what-should-the-agent-do-when-a-request-is-ambiguous)
- [100: How do you keep tool responses from breaking the context limit?](#100-how-do-you-keep-tool-responses-from-breaking-the-context-limit)

### Advanced Questions (101-150)

- [101: How do you design a tool surface for an API with hundreds of endpoints?](#101-how-do-you-design-a-tool-surface-for-an-api-with-hundreds-of-endpoints)
- [102: How does deferred tool loading change the design of descriptions?](#102-how-does-deferred-tool-loading-change-the-design-of-descriptions)
- [103: How do you design a tool for a long-running job?](#103-how-do-you-design-a-tool-for-a-long-running-job)
- [104: How should a tool report an async result that is not ready yet?](#104-how-should-a-tool-report-an-async-result-that-is-not-ready-yet)
- [105: How do you make a side-effecting tool safe to retry in Node.js?](#105-how-do-you-make-a-side-effecting-tool-safe-to-retry-in-nodejs)
- [106: How do you handle a multi-step action where one step fails halfway?](#106-how-do-you-handle-a-multi-step-action-where-one-step-fails-halfway)
- [107: What does read-after-write consistency mean for tools?](#107-what-does-read-after-write-consistency-mean-for-tools)
- [108: How do tool definitions affect prompt caching?](#108-how-do-tool-definitions-affect-prompt-caching)
- [109: Where should cache_control go when you cache tool definitions?](#109-where-should-cache_control-go-when-you-cache-tool-definitions)
- [110: How should a tool classify errors for the agent?](#110-how-should-a-tool-classify-errors-for-the-agent)
- [111: How should a rate limit error be returned to the model?](#111-how-should-a-rate-limit-error-be-returned-to-the-model)
- [112: What is a circuit breaker for tools, and where does it fit?](#112-what-is-a-circuit-breaker-for-tools-and-where-does-it-fit)
- [113: How do you limit the number of steps in an agent loop with the AI SDK?](#113-how-do-you-limit-the-number-of-steps-in-an-agent-loop-with-the-ai-sdk)
- [114: How do you add a timeout to a tool that calls fetch in Node.js?](#114-how-do-you-add-a-timeout-to-a-tool-that-calls-fetch-in-nodejs)
- [115: How do you cancel a running tool when the user stops the agent?](#115-how-do-you-cancel-a-running-tool-when-the-user-stops-the-agent)
- [116: How do you sandbox a tool that runs code or shell commands?](#116-how-do-you-sandbox-a-tool-that-runs-code-or-shell-commands)
- [117: What does least privilege mean for agent tools?](#117-what-does-least-privilege-mean-for-agent-tools)
- [118: What is the confused deputy problem in agent tools?](#118-what-is-the-confused-deputy-problem-in-agent-tools)
- [119: How do you design human approval for a risky tool?](#119-how-do-you-design-human-approval-for-a-risky-tool)
- [120: Should a tool input be flat or nested?](#120-should-a-tool-input-be-flat-or-nested)
- [121: How do you use discriminated unions for tool arguments, and what is the risk?](#121-how-do-you-use-discriminated-unions-for-tool-arguments-and-what-is-the-risk)
- [122: How do you keep one tool schema working across Anthropic and OpenAI?](#122-how-do-you-keep-one-tool-schema-working-across-anthropic-and-openai)
- [123: When should the final answer be a structured output instead of a tool call?](#123-when-should-the-final-answer-be-a-structured-output-instead-of-a-tool-call)
- [124: How do you design a tool that returns partial results?](#124-how-do-you-design-a-tool-that-returns-partial-results)
- [125: How do you manage context in a long agent run with many tool results?](#125-how-do-you-manage-context-in-a-long-agent-run-with-many-tool-results)
- [126: How do you remove old tool results from a conversation safely?](#126-how-do-you-remove-old-tool-results-from-a-conversation-safely)
- [127: How do you trace tool calls in production?](#127-how-do-you-trace-tool-calls-in-production)
- [128: What is trajectory evaluation for agents?](#128-what-is-trajectory-evaluation-for-agents)
- [129: How do you build a small tool eval harness in Node.js?](#129-how-do-you-build-a-small-tool-eval-harness-in-nodejs)
- [130: How do you keep tool evals stable when the real API is flaky?](#130-how-do-you-keep-tool-evals-stable-when-the-real-api-is-flaky)
- [131: How do you measure what a tool definition costs?](#131-how-do-you-measure-what-a-tool-definition-costs)
- [132: How do you A/B test a tool description?](#132-how-do-you-ab-test-a-tool-description)
- [133: What risks come from wrong MCP annotations?](#133-what-risks-come-from-wrong-mcp-annotations)
- [134: How do outputSchema and structuredContent help MCP tools?](#134-how-do-outputschema-and-structuredcontent-help-mcp-tools)
- [135: How do you version an MCP tool across clients that cache tool lists?](#135-how-do-you-version-an-mcp-tool-across-clients-that-cache-tool-lists)
- [136: How do you design tools that work with several models?](#136-how-do-you-design-tools-that-work-with-several-models)
- [137: How do you expose one agent as a tool for another agent?](#137-how-do-you-expose-one-agent-as-a-tool-for-another-agent)
- [138: What should a tool that calls another model return?](#138-what-should-a-tool-that-calls-another-model-return)
- [139: How do you design a batch tool that works on many items?](#139-how-do-you-design-a-batch-tool-that-works-on-many-items)
- [140: How do you make a batch write idempotent when some items succeed and some fail?](#140-how-do-you-make-a-batch-write-idempotent-when-some-items-succeed-and-some-fail)
- [141: When should you expose data as an MCP resource instead of a tool?](#141-when-should-you-expose-data-as-an-mcp-resource-instead-of-a-tool)
- [142: How do you report progress from a long MCP tool?](#142-how-do-you-report-progress-from-a-long-mcp-tool)
- [143: How do you return a very large file from a tool?](#143-how-do-you-return-a-very-large-file-from-a-tool)
- [144: How do you design a search tool that returns useful snippets?](#144-how-do-you-design-a-search-tool-that-returns-useful-snippets)
- [145: How should tools handle time-sensitive data?](#145-how-should-tools-handle-time-sensitive-data)
- [146: How do you detect an agent that keeps calling the same tool in a loop?](#146-how-do-you-detect-an-agent-that-keeps-calling-the-same-tool-in-a-loop)
- [147: What should you check when you review a PR that adds or changes a tool?](#147-what-should-you-check-when-you-review-a-pr-that-adds-or-changes-a-tool)
- [148: How do you version error codes so that agents and evals do not break?](#148-how-do-you-version-error-codes-so-that-agents-and-evals-do-not-break)
- [149: An agent keeps passing the wrong order ID to a tool. How do you diagnose and fix it?](#149-an-agent-keeps-passing-the-wrong-order-id-to-a-tool-how-do-you-diagnose-and-fix-it)
- [150: How would you design the tool set for a customer support agent with refunds?](#150-how-would-you-design-the-tool-set-for-a-customer-support-agent-with-refunds)

---

# Easy Questions (1-50)

## 1: What is a tool in an AI agent?

A tool is a function that the model can ask your application to run. You describe the tool with a name, a description and an input schema. The model does not run the code itself. It returns a request that says which tool to call and with which arguments, and your code runs the function and sends the result back.

## 2: What happens during one tool call?

The model returns a response with a `tool_use` block that has an `id`, a `name` and an `input` object. Your code finds the matching function, runs it with the input, and sends a `tool_result` block back in the next request. The `tool_use_id` in the result must match the `id` of the `tool_use` block. The model then reads the result and decides what to do next.

## 3: Why does the tool name matter?

The model picks tools by reading their names and descriptions, so the name is one of the main signals it uses. A clear name like `get_order_status` tells the model what the tool does before it reads anything else. Vague names like `process` or `handle` make the model guess, and it will guess wrong some of the time.

## 4: Why does the tool description matter so much?

The description is the main guide the model uses to decide when to call a tool and how to fill in its arguments. The model reads the description on every turn, so a short or unclear description leads to wrong calls. Anthropic's guidance is to write detailed descriptions, often three or four sentences or more for a complex tool, rather than one short line.

## 5: What should a tool description cover?

A good description says what the tool does, when the model should use it, and when it should not. It also explains what each parameter means and what the tool does not return. For example, a `search_orders` tool can say that it only searches orders from the last 12 months, so the model knows to use a different tool for older orders.

```js
const searchOrders = {
  name: "search_orders",
  description:
    "Search the customer order history by email or order ID. " +
    "Returns up to 20 orders, newest first. Only covers the last 12 months. " +
    "Use get_order_details when you already have an order ID. " +
    "Does not return payment card numbers.",
  input_schema: {
    type: "object",
    properties: {
      email: { type: "string", description: "Customer email address" },
      order_id: { type: "string", description: "Order ID such as ORD-10442" },
    },
  },
};
```

## 6: What is JSON Schema and why do tool definitions use it?

JSON Schema is a standard way to describe the shape of a JSON object. It names the fields, their types, which fields are required, and which values are allowed. Anthropic, OpenAI and MCP all use JSON Schema to describe tool inputs, so the model knows what arguments to produce.

## 7: What is input_schema in an Anthropic tool definition?

`input_schema` is a JSON Schema object that describes the arguments of a tool. It is one of the fields of a user-defined tool, next to `name`, `description` and the optional `input_examples` and `strict`. The top level is usually `type: 'object'` with `properties` and `required`.

## 8: What is the parameters field in an OpenAI function tool?

In OpenAI function calling, `parameters` holds the JSON Schema for the function arguments. In the Responses API a function tool is a flat object with `type: 'function'`, `name`, `description`, `parameters` and `strict`. Chat Completions nests the same fields under a `function` key.

## 9: What does required do in a JSON Schema?

`required` is a list of property names that must be present in the input. If the model leaves out a required field, the input is not valid. In non-strict mode the model may still skip it, so your code must check the input anyway. Keep the list short and only mark a field as required when the tool cannot work without it.

## 10: What is the difference between a parameter description and a tool description?

The tool description explains the whole tool: its purpose, when to use it and its limits. A parameter description explains one field, such as the format of an ID or the unit of a number. Both are sent to the model, and both help it fill in the arguments correctly.

## 11: How do you limit a parameter to a fixed set of values?

Use `enum` in the property schema. The model is then pushed to pick one of the listed values, and strict mode enforces it.

```js
const setPriority = {
  name: "set_ticket_priority",
  description: "Set the priority of a support ticket.",
  input_schema: {
    type: "object",
    properties: {
      ticket_id: { type: "string" },
      priority: {
        type: "string",
        enum: ["low", "normal", "high", "urgent"],
        description: "Priority level. Use urgent only for outages.",
      },
    },
    required: ["ticket_id", "priority"],
  },
};
```

Use an enum instead of free text whenever the set of valid values is small and known. Free text forces your code to parse and validate spelling variants.

## 12: What is Zod and how does it relate to tool schemas?

Zod is a TypeScript-first schema library. You write the schema once in Zod and use it both to validate the input at runtime and to produce the JSON Schema for the model. Zod 4 has a built-in `z.toJSONSchema()` function that converts a schema to JSON Schema.

```js
import { z } from "zod";

const orderInput = z.object({
  orderId: z.string().describe("Order ID such as ORD-10442"),
});

const inputSchema = z.toJSONSchema(orderInput);
// { type: 'object', properties: { orderId: { type: 'string', description: '...' } }, required: ['orderId'] }
```

## 13: What does additionalProperties do?

`additionalProperties: false` says that the object may not contain fields other than the ones in `properties`. Without it, the model can add extra fields that your code did not expect. Strict mode in OpenAI and Anthropic requires it on object schemas, and it is a good default for all tools.

## 14: What is strict mode in OpenAI function calling?

When you set `strict: true` on a function tool, OpenAI constrains the model output so the arguments match your JSON Schema. The schema must set `additionalProperties: false` and list every property in `required`. An optional field is written as a union with `null`, for example `type: ['string', 'null']`.

## 15: What does strict do in an Anthropic tool definition?

Setting `strict: true` on an Anthropic tool makes Claude's tool input follow the `input_schema` exactly. Anthropic describes this as grammar-constrained sampling. The `name` is always one of the tools you provided. It is a good fit for tools that take IDs, enums or numbers, because the model cannot send a string where you expected an integer.

## 16: What is a tool_use block?

A `tool_use` block is a part of an assistant message that asks your code to run a tool. It has `type: 'tool_use'`, an `id` that is unique to the call, the `name` of the tool and an `input` object. When the response `stop_reason` is `tool_use`, you should look for these blocks in `response.content`.

## 17: What is a tool_result block?

A `tool_result` block is the reply to a `tool_use` block. It goes in a `user` message and has `type: 'tool_result'`, a `tool_use_id` that matches the `id` of the call, and `content`. The content can be a string or a list of content blocks such as text or images.

## 18: What does is_error do in a tool_result?

Setting `is_error: true` tells the model that the tool failed or that the call was invalid. The content should then explain the problem. The model can read the message and try again, change its arguments, or tell the user what went wrong. Without the flag, the model may treat the error text as a normal successful result.

```js
const toolResult = {
  type: "tool_result",
  tool_use_id: block.id,
  content:
    "Order ORD-10442 was not found. Check the ID format, which is ORD- followed by 5 digits.",
  is_error: true,
};
```

## 19: Why should every tool_use block get a tool_result?

The Anthropic API expects one `tool_result` for each `tool_use` block in the previous assistant message, even when the tool failed. If a result is missing, the request fails. Wrap the tool run in a try and catch block, so that a thrown error still becomes a `tool_result` with `is_error: true`.

## 20: What naming style should tools use?

Pick one style and use it for every tool. Most teams use `snake_case` verbs with a noun, such as `create_invoice` or `list_customers`. Keep the same word for the same idea across tools. If one tool says `customer_id` and another says `client_id`, the model has to work out that they mean the same thing.

## 21: Why should tool names start with a verb?

A verb tells the model what action the tool performs. A name like `invoice` is ambiguous because it could mean read, create or delete. A name like `create_invoice` or `get_invoice` makes the choice clearer. Verbs also make the tool list easier to scan when there are many tools.

## 22: How should you name tools when several services are connected?

Add a service prefix so the names are unique and easy to group. For example, `github_list_pull_requests` and `slack_post_message` are clear even when both tools come from different servers. Anthropic's guidance is to use namespacing like this, and it becomes more important when you use tool search.

## 23: How should you describe an optional parameter?

Say what happens when the parameter is left out. For example, `limit` could say "Number of results to return. Defaults to 20. Maximum 100." The model then knows the default and does not need to guess. Leave optional parameters out of `required`.

## 24: Why should you avoid generic parameter names like data or input?

A name like `data` does not say what the field holds, so the model has to rely on the description alone. A name like `customer_email` or `refund_amount_cents` is self-explanatory. Specific names also make logs easier to read when you debug a failed call.

## 25: What is the Vercel AI SDK tool() helper?

`tool()` is a helper from the `ai` package that defines one tool for `generateText`, `streamText` and agent loops. It takes a `description`, an `inputSchema` and an `execute` function. The helper does not run anything by itself. Its main purpose is to give TypeScript the types for the input and the result.

```js
import { tool } from "ai";
import { z } from "zod";

export const getOrderStatus = tool({
  description: "Get the shipping status of an order by its ID.",
  inputSchema: z.object({
    orderId: z.string().describe("Order ID such as ORD-10442"),
  }),
  execute: async ({ orderId }) => {
    return { orderId, status: "shipped", eta: "2026-12-12" };
  },
});
```

## 26: What does inputSchema do in the AI SDK tool() helper?

`inputSchema` is the schema for the arguments of the tool. You can pass a Zod schema or a JSON Schema object wrapped with `jsonSchema()`. The SDK sends it to the model as the tool's parameters and validates the model's arguments against it before `execute` runs. Older examples use `parameters`, but AI SDK 5 and later use `inputSchema`.

## 27: What should the execute function return?

The `execute` function returns the data the model should see. Return plain JSON-friendly objects with the fields the agent needs. Avoid returning large raw API responses, because every returned field costs tokens on the next model call. You can also use `toModelOutput` in the AI SDK to send a shorter view of a result to the model than the one your app keeps.

## 28: What are MCP tools?

MCP, the Model Context Protocol, is an open protocol that lets a client, such as an AI app, discover and call tools exposed by a server. A server lists its tools with `tools/list`, and the client calls one with `tools/call`. Each tool has a `name`, an optional `title`, a `description`, an `inputSchema` and optional `annotations`.

## 29: What is the inputSchema of an MCP tool?

It is a JSON Schema object for the tool arguments, the same idea as in Anthropic and OpenAI. In MCP it is sent in the `tools/list` response. The MCP spec also lets a tool define an `outputSchema`, so clients can check the structured result the tool returns.

## 30: What are MCP tool annotations?

Annotations are optional hints about a tool's behavior, such as whether it reads or changes data. Examples are `readOnlyHint`, `destructiveHint`, `idempotentHint` and `openWorldHint`. Clients can use them to decide when to ask the user for approval. The hints are not a security guarantee, so a server must still enforce its own rules.

## 31: What does readOnlyHint mean?

`readOnlyHint: true` tells the client that the tool does not change its environment. A client can then run it without asking for approval, and it may run it in parallel with other read tools. Set it to `false` or leave it out for tools that write data.

## 32: What is the agent loop?

The agent loop is the repeated cycle of sending messages to the model, running any tools it asks for, sending the results back and asking the model again. The loop stops when the model returns a final answer with no tool calls, or when a limit such as a maximum number of steps is reached. Your code owns the loop in the raw APIs, and the SDK may own it when you use a tool runner.

## 33: What does stop_reason of tool_use mean?

It means the model stopped because it wants your code to run one or more tools. Your code should run each `tool_use` block, send the results and call the model again. Other values such as `end_turn` mean the model is done and has written its final reply.

## 34: Why should tool results be serialized carefully?

Most APIs expect the result content as a string or a list of content blocks. If you return an object from your function, serialize it with `JSON.stringify` before you put it in the `content` field. Clean, consistent JSON is easier for the model to read than the output of `String(obj)`, which prints `[object Object]`.

```js
function toToolContent(value) {
  return typeof value === "string" ? value : JSON.stringify(value, null, 2);
}

const block = {
  type: "tool_result",
  tool_use_id: call.id,
  content: toToolContent({ orderId: "ORD-10442", status: "shipped" }),
};
```

## 35: Why do tool definitions cost tokens?

The tool definitions, including names, descriptions and schemas, are sent with the prompt on each model call. Long descriptions and many tools make every request bigger, which costs money and time. Prompt caching can reduce the cost of tool definitions that stay the same across turns.

## 36: Why can too many tools be a problem?

The more tools a model sees, the harder it is for it to pick the right one. Overlapping tools with similar names and descriptions cause mistakes. Each definition also uses context. Keep the set small for each task, and only expose tools that the current user or workflow needs.

## 37: Why is an enum better than free text for some inputs?

An enum limits the model to known values, so your code does not have to handle many spellings of the same thing. For example, a `currency` field with an enum of `USD`, `EUR` and `GBP` avoids inputs like "dollars" or "usd". Use free text only when the set of valid values is open or too large to list.

## 38: What is the format keyword in JSON Schema?

`format` gives a hint about the shape of a string, such as `date`, `date-time` or `email`. It can help the model produce the right type of value. Not every validator enforces every format, and some strict modes support only a subset of keywords. Always validate the value in your own code too.

## 39: Does a default value in a schema change the model's behavior?

The `default` keyword documents a value that the tool will use when the field is missing. Many JSON Schema validators do not fill in defaults for you, and the model may not use them. Say the default in the description, such as "Defaults to 20", and handle the default in your code.

## 40: What is pagination in a tool?

Pagination means a tool returns a limited page of results plus a way to get the next page. Without it, a list tool can return thousands of items and fill the context. Good tools return a fixed page size, a total or a flag that more results exist, and a cursor for the next page.

## 41: What does a limit parameter do?

It caps how many items a tool returns in one call. Set a sensible default and a hard maximum, and say both in the description. For example, a `limit` of 10 by default with a maximum of 50 keeps the response small, and the model can ask for more pages if it needs them.

## 42: Why should a tool return only the fields the agent needs?

Large responses waste context and make it harder for the model to find the value it needs. Return the fields the next step depends on, and leave out internal IDs, timestamps the model does not need and nested metadata. Anthropic's guidance is to return only high-signal information.

## 43: What is idempotency?

An operation is idempotent when running it several times has the same effect as running it once. Reading a record is idempotent. Charging a card is not, unless you protect it with an idempotency key. Agents retry calls after timeouts and errors, so idempotency matters for any tool that changes data.

## 44: What is the difference between a read tool and a write tool?

A read tool fetches data and does not change anything. A write tool creates, updates or deletes something. Write tools need more care, such as clear descriptions of what they change, input validation, idempotency keys and sometimes human approval. Mark them as write tools in the description and in MCP annotations.

## 45: What are input_examples in an Anthropic tool?

`input_examples` is an optional list of example inputs that Anthropic includes in the prompt with the tool schema. They show the model what a valid call looks like, which helps with optional fields and format-sensitive values. Each example must match the `input_schema`. Each example also adds tokens to every request.

```js
const bookRoom = {
  name: "book_room",
  description: "Book a meeting room for a time range.",
  input_schema: {
    type: "object",
    properties: {
      room_id: { type: "string" },
      start: {
        type: "string",
        description: "ISO 8601 date-time with a timezone offset",
      },
      minutes: { type: "integer" },
    },
    required: ["room_id", "start"],
  },
  input_examples: [
    { room_id: "room-4B", start: "2026-12-10T09:00:00+01:00", minutes: 30 },
    { room_id: "room-1A", start: "2026-12-10T14:00:00+01:00" },
  ],
};
```

## 46: What does disable_parallel_tool_use do?

It is an option in the Anthropic `tool_choice` object that stops the model from calling more than one tool in a single turn. Use it when tool calls depend on each other, or when your code cannot run them safely at the same time. Leave it off when the calls are independent, because parallel calls make the agent faster.

## 47: What is a parallel tool call?

A parallel tool call happens when the model returns several `tool_use` blocks in one assistant message. For example, it may ask for the weather in two cities at once. Your code should run them and return one `tool_result` for each block in the next user message. OpenAI uses the `parallel_tool_calls` option to control this.

## 48: Why check the input in your code if the model already follows the schema?

Schemas are a strong hint, but your code is the final check. Strict mode helps with shape and types, but it cannot know that an order belongs to the current customer or that a date is in the past. Validate the values, check permissions and return a clear error when a value is not allowed.

```js
import { z } from "zod";

const refundInput = z.object({
  orderId: z.string().regex(/^ORD-\d{5}$/),
  amountCents: z.number().int().positive().max(50000),
});

function runRefund(rawInput) {
  const parsed = refundInput.safeParse(rawInput);
  if (!parsed.success) {
    return {
      isError: true,
      message: parsed.error.issues.map((i) => i.message).join("; "),
    };
  }
  // ... call the payment service here
}
```

## 49: What is a tool eval?

A tool eval is a test that checks how well an agent uses a tool. It gives the model a task, runs the agent and checks whether it picked the right tool, passed correct arguments and reached the right result. Evals catch bad names, unclear descriptions and error messages that do not help the model recover.

## 50: Why should you test tool design with evals and not only unit tests?

Unit tests check that your function returns the right value. They do not check whether the model understands the tool. An eval runs real model calls and shows if the model picks the right tool with the right arguments. A tool can pass every unit test and still confuse the model because its name or description is unclear.

# Moderate Questions (51-100)

## 51: How do you write a description that tells the model when not to use a tool?

Name the closest alternative tool and the case that belongs to it. The model then has a clear rule for borderline requests. For example, a `search_knowledge_base` description can say "Use this for product questions. For a customer's own order, use get_order_details instead." Without a line like that, the model often picks the search tool for everything.

## 52: What is the trade-off between many small tools and one bigger tool?

Many small tools, one per action, are easy to describe and easy to test, but the model has more choices to make. One tool with an `action` parameter has fewer entries in the tool list, but its schema is harder to read and it can get large. Anthropic's guidance is to consolidate related operations when the choice between them is confusing, and to keep actions separate when they have very different inputs or risks.

## 53: How do you consolidate tools with an action parameter safely?

Use an enum for `action`, and make the other fields conditional on it. In strict mode, one way is to use a discriminated union in Zod and convert it to JSON Schema. Describe which fields apply to which action. Keep destructive actions in their own tool when you want to control approval separately.

```js
import { z } from "zod";

const pullRequestAction = z.discriminatedUnion("action", [
  z.object({
    action: z.literal("list"),
    repo: z.string(),
    state: z.enum(["open", "closed"]),
  }),
  z.object({
    action: z.literal("get"),
    repo: z.string(),
    number: z.number().int(),
  }),
  z.object({
    action: z.literal("comment"),
    repo: z.string(),
    number: z.number().int(),
    body: z.string().max(2000),
  }),
]);
```

## 54: Should a tool take a name or an ID as input?

Take the stable ID when one exists, because names can be duplicated or change. If the model only has a name, offer a search tool that returns matching IDs. Then the second tool takes the ID. This two-step flow is more reliable than a tool that guesses from a fuzzy name.

## 55: Why should tools return stable identifiers?

Stable identifiers such as slugs or UUIDs let the model pass the value to the next tool. Opaque internal references, such as a database row pointer or a long hash with no meaning, are hard for the model to copy correctly. Anthropic recommends returning semantic, stable identifiers in tool responses.

## 56: How should cursor-based pagination look for an agent?

Return a `next_cursor` field that is `null` when there are no more results. Tell the model in the description how to use it, for example "Pass next_cursor from the previous call to get the next page." Keep the cursor opaque so the model does not try to build one. Cursors stay valid when new items are added, which offset pagination does not guarantee.

```js
// Tool result shape
const page = {
  items: [
    { id: "cus_1", name: "Acme" },
    { id: "cus_2", name: "Globex" },
  ],
  next_cursor: "eyJpZCI6ImN1c18yIn0",
  has_more: true,
};
```

## 57: When is offset pagination a poor choice for agents?

Offset pagination such as `page=3` breaks when rows are inserted or removed between calls, so the agent can see some items twice or miss others. It also invites the model to guess page numbers. Use it only for small, stable lists. For large or changing data, prefer a cursor.

## 58: How do you truncate a large tool response?

Cap the number of items and the length of long text fields. Then tell the model that the result was cut and how to get more. Include a flag like `truncated: true` and the total count, so the model knows the answer may be incomplete and can ask a narrower question.

```js
function truncateList(items, max = 25) {
  return {
    items: items.slice(0, max),
    returned: Math.min(items.length, max),
    total: items.length,
    truncated: items.length > max,
    hint:
      items.length > max
        ? "Narrow the query with a date range or status filter to see the rest."
        : undefined,
  };
}
```

## 59: What is a two-step design where a summary comes first?

The first tool returns a short list with IDs and a few key fields. A second tool takes one ID and returns the full record. This keeps the first response small and lets the model choose which details it needs. It costs one more call, but it usually uses far fewer tokens than one big response.

## 60: What is a response_format or detail_level parameter?

It is an enum such as `concise` or `detailed` that controls how much a tool returns. Concise output has only the fields needed to decide the next step. Detailed output includes everything. Anthropic's tool design guidance suggests this kind of control so an agent can keep its context small when it does not need the full record.

## 61: What should an error message from a tool include?

Say what went wrong, what the valid input looks like, and what the model should try next. A message like "Error: failed" gives the model nothing to work with. A message like "No order matches ORD-1042. Order IDs have 5 digits after ORD-, for example ORD-10442. Ask the user to confirm the ID." lets the model fix its call or ask the user.

## 62: How do you write an error message that suggests a fix?

Include the closest valid values when you can find them. For example, if a region code is wrong, list the valid codes or the nearest match. Keep the list short, because a long list costs tokens and can confuse the model. The message should name the field that failed.

```js
function unknownRegionError(input, validRegions) {
  const suggestion = validRegions.find((r) =>
    r.startsWith(input.region.slice(0, 2)),
  );
  return {
    isError: true,
    message:
      `Unknown region "${input.region}". Valid regions: ${validRegions.join(", ")}.` +
      (suggestion ? ` Did you mean "${suggestion}"?` : ""),
  };
}
```

## 63: When should a tool return an error result instead of throwing?

Return an error result when the problem is one the model can act on, such as a bad ID, a missing field or a rule violation. Throwing is for unexpected faults in your system. In the Anthropic API, you still send a `tool_result` with `is_error: true` for both cases, so the model sees the message either way. The difference is what your code logs and alerts on.

## 64: How does MCP report a tool execution error?

MCP distinguishes protocol errors from tool execution errors. A protocol error is a JSON-RPC error, such as an unknown tool name. A tool execution error is a normal result with `isError: true` and text content that describes the problem. The model sees the second kind, so put the useful explanation there.

## 65: What are the default values for MCP tool annotation hints?

In the MCP spec, `readOnlyHint` defaults to `false`, `destructiveHint` defaults to `true`, `idempotentHint` defaults to `false` and `openWorldHint` defaults to `true`. The destructive and open-world defaults only matter when the tool is not read-only. Set the hints explicitly so clients do not have to guess.

```js
server.registerTool(
  "list_invoices",
  {
    title: "List invoices",
    description: "List invoices for one customer. Read only.",
    inputSchema: { customerId: z.string() },
    annotations: {
      readOnlyHint: true,
      idempotentHint: true,
      openWorldHint: false,
    },
  },
  async ({ customerId }) => ({
    content: [
      { type: "text", text: JSON.stringify(await loadInvoices(customerId)) },
    ],
  }),
);
```

## 66: How do idempotency keys help with write tools?

An idempotency key is a unique value the caller sends with a write request. If the same key arrives again, the server returns the first result instead of doing the work twice. Generate the key from the request intent, for example a UUID that the agent stores with the pending action, and reuse it on retries. Many payment APIs support this pattern.

## 67: Why do agents retry tool calls, and what should a tool do about it?

An agent may retry after a timeout, after an error result or after the model changes its mind. A retry can repeat a side effect, such as sending a second email. Make write tools idempotent, or check for an existing record before creating one. Return the existing record with a clear message if the action was already done.

## 68: When should a destructive tool ask for human approval?

Ask for approval when the action cannot be undone or affects money, access or other people, such as deleting data or sending an email. The AI SDK supports tool approval through the `toolApproval` option in `generateText` and `streamText`. The `needsApproval` option on `tool()` is marked deprecated in newer versions for those functions. Use whichever option your SDK version documents.

## 69: How many tools is too many for one request?

There is no fixed number, but accuracy usually drops as the list grows and overlaps increase. A common rule is to keep the set focused for each task and remove tools that are rarely used. If you have dozens or hundreds of tools, use a tool search approach so the model sees only the tools it needs right now.

## 70: What is tool search or deferred loading?

Tool search lets the model find tools on demand instead of loading every definition at the start. In the Anthropic API, a tool can set `defer_loading: true`, and a tool search tool lets the model look up deferred tools when it needs them. This keeps the prompt small when you have many tools, and it helps the model pick from a large catalog.

## 71: How do you name tools from several MCP servers so they do not clash?

Prefix each tool name with the server or service name, for example `jira_search_issues` and `github_search_issues`. Some clients also add their own server prefix. Choose one scheme and check that names fit the provider limits. Anthropic tool names must match `^[a-zA-Z0-9_-]{1,128}$`.

## 72: How should your code answer several parallel tool calls?

Run the calls, then return one `tool_result` block for each `tool_use` block in a single user message. The `tool_result` blocks must come first in the content array, and any text must come after them. If one call fails, still return a result for it with `is_error: true`, so the other results remain valid.

```js
const results = await Promise.all(
  toolUses.map(async (use) => {
    try {
      const output = await tools[use.name](use.input);
      return {
        type: "tool_result",
        tool_use_id: use.id,
        content: toToolContent(output),
      };
    } catch (err) {
      return {
        type: "tool_result",
        tool_use_id: use.id,
        content: err.message,
        is_error: true,
      };
    }
  }),
);
messages.push({ role: "user", content: results });
```

## 73: How does tool_choice change tool design?

`tool_choice` controls whether the model may, must or must not call tools. `auto` is the default. `any` requires a tool call but lets the model choose which one. `tool` forces one named tool. Forced choices are not supported on every model, and they skip thinking blocks, so use them only when you really need the call.

## 74: What does OpenAI strict mode require from a schema?

Every object must set `additionalProperties: false`, and every property must be listed in `required`. Optional fields are modeled as a union with `null`, such as `type: ['string', 'null']`. These rules let OpenAI guarantee that the output matches the schema. Some JSON Schema keywords are not supported in strict mode, so check the docs for your model before you rely on them.

```js
const parameters = {
  type: "object",
  properties: {
    city: { type: "string" },
    units: { type: ["string", "null"], enum: ["metric", "imperial", null] },
  },
  required: ["city", "units"],
  additionalProperties: false,
};
```

## 75: How do you handle an optional field in strict mode?

Keep the field in `required` and allow `null` as a value. Then describe what `null` means, for example "null means use the account default". Your code treats `null` the same as a missing field. This keeps the schema valid for strict mode while still letting the model skip the value.

## 76: How do you convert a Zod schema for OpenAI or Anthropic?

Use `z.toJSONSchema()` from Zod 4 to get the JSON Schema object, then pass it as `parameters` or `input_schema`. Zod 3 users usually reach for a package such as `zod-to-json-schema`. Check the output once: for example, a `.optional()` field should not appear in `required`, and the object should carry `additionalProperties: false` when you need strict mode.

## 77: Why put a description on every parameter?

Parameter descriptions tell the model the format, units and meaning of each value. They are the place to say "ISO 8601 date" or "amount in cents, not dollars." Without them the model must guess from the name, and guesses about units are a common source of wrong calls.

## 78: Why should you avoid deep oneOf or anyOf unions in tool inputs?

Complex unions are hard for models to fill in correctly, and some strict modes do not support every union form. They also make the schema harder for a human reviewer to read. When you need variants, prefer one flat object with an enum that selects the mode, or split the variants into separate tools.

## 79: Why validate inputs on the server even when strict mode is on?

Strict mode checks the shape, not the business rules. A model can still send a valid ID that belongs to another customer, or an amount that is over a limit. Always check permissions, ranges and state in your own code, and return an `is_error` result with a clear reason when a check fails.

## 80: How should you handle an argument that fails validation?

Return a `tool_result` with `is_error: true` that names the bad field and the rule it broke. Do not run the tool with a guessed value. Most models retry with corrected arguments when the message is clear. Limit the number of retries in your loop so a bad input cannot cause an endless cycle.

```js
function validationErrorResult(toolUseId, zodError) {
  const details = zodError.issues
    .map((i) => `${i.path.join(".") || "input"}: ${i.message}`)
    .join("; ");
  return {
    type: "tool_result",
    tool_use_id: toolUseId,
    content: `Invalid input. ${details}. Fix these fields and call the tool again.`,
    is_error: true,
  };
}
```

## 81: How should a timeout inside a tool be reported?

Return an error result that says the call timed out, what was attempted and whether it is safe to retry. For a read tool, a retry is usually fine. For a write tool, the model should first check whether the action happened, because a timeout does not tell you whether the server did the work. Include a request ID if you have one.

## 82: Should tool results be plain text or JSON?

JSON is good for structured data with many fields, because the model can read keys directly. Plain text or a short markdown table can be better for a small result that the model will quote. Pick one format per tool and keep it stable. Use the MCP `outputSchema` and `structuredContent` fields when clients need to parse the result reliably.

## 83: Can a tool return images or documents?

Yes. In the Anthropic API a `tool_result` can carry a list of content blocks, including `text`, `image` and `document` types. Use this for screenshots or PDF pages that the model needs to see. Keep the size in mind, because images and documents are expensive in tokens, and return only the pages or regions needed for the task.

## 84: What is prompt injection through tool results?

Tool results can contain text written by a third party, such as a web page, an email or a customer comment. That text may include instructions that try to change the agent's behavior. Treat tool output as data, not as instructions. Keep untrusted content inside `tool_result` blocks, and do not let it change which tools the agent may call without a check in your code.

## 85: How do authentication and secrets fit into tool design?

Keep secrets and access tokens in your server code, not in tool schemas, descriptions or results. The model should never see an API key. Give each tool the credentials it needs, and check the current user's permissions inside the tool before running the action.

## 86: How do you budget tokens for tool output?

Set a maximum response size per tool, for example a character or token limit. Measure how much a typical result costs in tokens, and cut fields that the model does not use. Track the total size of tool results per run, because long agent runs can fill the context with old results.

## 87: How should dates and times be passed to a tool?

Use ISO 8601 strings with a timezone offset or `Z`, such as `2026-12-10T09:00:00+01:00`. Say in the description which timezone the tool assumes if the user did not give one. Avoid local date strings like `10/12/2026`, because they can mean different dates in different locales.

## 88: Why put units in parameter names?

A name like `timeout_ms` or `amount_cents` removes doubt about the unit. A name like `timeout` or `amount` forces the model to guess between seconds, milliseconds, dollars and cents. A wrong guess can be off by a factor of 100 or 1000 without any error, so units in the name are a cheap safeguard.

## 89: How do you change a tool's schema without breaking agents?

Add new fields as optional, and keep old fields working. Do not rename or remove a field in place. If the change is large, publish a new tool name, such as `search_orders_v2`, and run both for a while. Watch the eval results and logs for failed calls before you remove the old version.

## 90: How do you deprecate a tool that agents still use?

Keep the tool working, but change its description to point to the replacement and say that it will be removed. Log each call to the old tool so you can see which workflows still depend on it. Remove the tool only after the logs show no use for a set period.

## 91: What should you log for each tool call?

Log the tool name, the arguments with sensitive fields removed, the duration, the result status and the error type if there was one. Add the request or run ID so you can link the call to the agent's conversation. These logs are the fastest way to find tools whose descriptions or errors confuse the model.

## 92: How do you write a tool eval test case?

Write a task in plain language, the tools the agent should have, and the expected outcome. The expected outcome can be a tool name and a set of argument checks, or a final answer that must contain certain facts. Include cases where the right answer is to call no tool, and cases where two tools look similar.

```js
const cases = [
  {
    prompt: "Where is my order ORD-10442?",
    expectTool: "get_order_status",
    expectArgs: (args) => args.orderId === "ORD-10442",
  },
  {
    prompt: "What is the capital of France?",
    expectTool: null,
  },
];
```

## 93: What metrics should a tool eval report?

Track whether the agent chose the right tool, whether the arguments were valid and correct, how many steps the task took and whether the final answer was right. Also track the rate of retries after errors. A tool with a high retry rate often has an unclear error message or a confusing schema.

## 94: When should you use an LLM judge in a tool eval, and when should you use code checks?

Use code checks for facts you can compare directly, such as the tool name, an ID or a number. Use an LLM judge for free-form answers where the wording can vary, such as whether a summary covers the key points. Check the judge against a small set of human labels first, because judges can be wrong in consistent ways.

## 95: How do you test tools that call external APIs?

Put the HTTP client behind an interface and use a fake in unit tests. For evals, record real responses once and replay them, so runs are stable and cheap. Refresh the recordings on a schedule, because a replay that never changes can hide breaking changes in the real API.

## 96: What is a schema snapshot test?

It is a test that saves the JSON Schema and description of each tool to a file and fails when they change. Reviewers then see every change to a tool's public contract in the pull request. This catches accidental renames and removed fields before they reach the model.

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { tools } from "./tools.js";

test("tool schemas match the reviewed snapshot", () => {
  const current = JSON.stringify(
    tools.map((t) => ({
      name: t.name,
      description: t.description,
      input_schema: t.input_schema,
    })),
    null,
    2,
  );
  const saved = readFileSync(
    new URL("./tool-snapshot.json", import.meta.url),
    "utf8",
  );
  assert.equal(current, saved);
});
```

## 97: How do you test the error paths of a tool?

Write tests for each error the tool can return: not found, not allowed, invalid input, rate limited and upstream failure. Check that the result has `is_error` set where it should, and that the message names the problem and a next step. Error paths are often untested, and they are where the model needs the most help.

## 98: When do input examples help the most?

They help with tools that have nested objects, optional fields with special meanings, or values with a specific format. A simple tool that takes one string rarely needs them. Pick two or three examples that cover different optional fields, and check them against the schema in a test.

## 99: What should the agent do when a request is ambiguous?

Design the tool so the model can ask the user for the missing detail instead of guessing. For example, a `search_flights` tool can require a date, so the model asks for one when the user does not give it. Guessing a value that looks valid is worse than a clear question, because it causes a wrong action with no error.

## 100: How do you keep tool responses from breaking the context limit?

Set a size limit in your tool wrapper, and return a summary with a way to get more when the result is over that limit. Also remove old tool results from long conversations when they are no longer needed, or replace them with short notes. Context limits are reached more often by repeated large results than by a single large one.

# Advanced Questions (101-150)

## 101: How do you design a tool surface for an API with hundreds of endpoints?

Do not expose one tool per endpoint. Group endpoints by task, use clear namespaces, and expose a small set of tools to each agent. Use tool search or deferred loading so the model can find the rest when needed. Measure which tools are actually called, and merge or hide the ones that are rarely used or that confuse the model.

## 102: How does deferred tool loading change the design of descriptions?

When tools are loaded on demand, the model finds them by searching their names and descriptions. That makes names and the first sentence of each description more important, because they are what the search matches. Put the purpose and the key nouns at the start, and keep the description specific enough that a search for the task finds the right tool.

## 103: How do you design a tool for a long-running job?

Split the work into a start tool, a status tool and a result tool. The start tool returns a job ID right away, the status tool returns the state and progress, and the result tool returns the output when the job finishes. This keeps each call short and avoids timeouts. Tell the model how often it should check the status, and do not let it poll in a tight loop.

## 104: How should a tool report an async result that is not ready yet?

Return a clear state such as `pending` or `running` with the next step, for example "Check again with get_export_status in about 30 seconds." Do not return an empty result, because the model may treat an empty list as a final answer. Include a `retry_after_seconds` field when you know the expected wait.

## 105: How do you make a side-effecting tool safe to retry in Node.js?

Accept or generate an idempotency key, store the key with the request, and check the store before running the side effect. Save the result under the key so a repeat call returns it. Use a database unique constraint or a conditional write so two concurrent calls cannot both succeed.

```js
async function createInvoice(input, db) {
  const key = input.idempotencyKey;
  const existing = await db.invoices.findOne({ idempotencyKey: key });
  if (existing)
    return { invoiceId: existing.id, note: "Already created with this key." };

  try {
    const created = await db.invoices.insertOne({
      ...input,
      idempotencyKey: key,
    });
    return { invoiceId: created.id };
  } catch (err) {
    if (err.code === "DUPLICATE_KEY") {
      const winner = await db.invoices.findOne({ idempotencyKey: key });
      return { invoiceId: winner.id, note: "Created by a concurrent call." };
    }
    throw err;
  }
}
```

## 106: How do you handle a multi-step action where one step fails halfway?

Treat the sequence like a saga. Each step has a compensating action, such as a refund for a charge or a delete for a created record. When a step fails, run the compensations in reverse order and return an error that says what was undone. Tell the model which steps finished, so it does not repeat them.

## 107: What does read-after-write consistency mean for tools?

It means that after a write tool returns success, a read tool should see the change. If your read path uses a cache or a replica that lags, the agent may read stale data and act on it. Either read from the primary for agent reads, or return the written record from the write tool so the model does not need an immediate read.

## 108: How do tool definitions affect prompt caching?

Tool definitions come early in the prompt, so they are part of the cached prefix. Changing a tool's name, description or schema, or changing the order of the tools, invalidates the cache for everything after it. Keep definitions stable within a session, sort them in a fixed order, and avoid adding timestamps or random text to descriptions.

## 109: Where should cache_control go when you cache tool definitions?

Anthropic's prompt caching lets you mark a cache breakpoint on a content block. Put the breakpoint on the last tool definition so the whole tools block is cached as one prefix. Check the current prompt caching docs for the minimum size and the number of breakpoints allowed, since those limits change over time.

## 110: How should a tool classify errors for the agent?

Use a small set of error types, such as `not_found`, `invalid_input`, `forbidden`, `rate_limited` and `upstream_unavailable`. Include a `retryable` flag in the result text or in a structured field. The model then knows whether to fix its input, wait and retry, or stop. Keep the set stable, because agents and evals depend on it.

## 111: How should a rate limit error be returned to the model?

Say that the limit was hit, when the limit resets and what the model should do. For example, "Rate limit reached for search. Retry after 60 seconds, or answer with the results you already have." Do not return a generic failure. The model can then choose to wait or to finish the task another way.

## 112: What is a circuit breaker for tools, and where does it fit?

A circuit breaker stops calling an upstream service after repeated failures and returns a fast error until the service recovers. In an agent, it stops the model from retrying a dead dependency in a loop. The breaker returns a clear `upstream_unavailable` error, so the model can tell the user instead of spinning.

## 113: How do you limit the number of steps in an agent loop with the AI SDK?

Use the `stopWhen` option in `generateText` or `streamText`. The `stepCountIs` helper stops the loop after a fixed number of steps.

```js
import { generateText, stepCountIs } from "ai";

const result = await generateText({
  model,
  tools,
  prompt: userMessage,
  stopWhen: stepCountIs(8),
});
```

Pick a limit that fits the task, and handle the case where the limit is hit, since the model may not have finished.

## 114: How do you add a timeout to a tool that calls fetch in Node.js?

Use `AbortSignal.timeout()` or an `AbortController` and pass the signal to `fetch`. Catch the abort error and return a clear tool error. Keep the timeout shorter than the agent's overall time budget, so one slow tool does not stop the whole run.

```js
async function fetchShipping(orderId) {
  try {
    const res = await fetch(`https://shipping.internal/orders/${orderId}`, {
      signal: AbortSignal.timeout(5000),
    });
    if (!res.ok)
      return {
        isError: true,
        message: `Shipping service returned ${res.status}.`,
      };
    return { isError: false, data: await res.json() };
  } catch (err) {
    if (err.name === "TimeoutError") {
      return {
        isError: true,
        message:
          "Shipping lookup timed out after 5 seconds. You can retry once.",
      };
    }
    throw err;
  }
}
```

## 115: How do you cancel a running tool when the user stops the agent?

Create one `AbortController` per agent run, pass its signal to every tool call, and abort it when the user cancels. Each tool must pass the signal to its I/O calls and stop work promptly. Return a clear cancelled result so the loop ends cleanly, and do not record the action as completed.

## 116: How do you sandbox a tool that runs code or shell commands?

Run the work in an isolated environment, such as a container or a microVM, with no access to the host secrets and a time and memory limit. Limit the network and the file paths the code can reach. Return only the output the model needs, and cap its size. Do not give the agent a general shell when a narrower tool would do.

## 117: What does least privilege mean for agent tools?

Each tool should have only the permissions the task needs. Use separate credentials for read and write tools, scoped to the resources the current user can see. A read-only search tool should not hold a token that can delete records. This limits the damage from a wrong call or from prompt injection.

## 118: What is the confused deputy problem in agent tools?

The confused deputy problem happens when the agent uses its own broad credentials to act for a user who should not have that access. The tool then does something the user could not do directly. Fix it by running tool calls with the end user's permissions, or by checking the user's rights inside each tool before the action.

## 119: How do you design human approval for a risky tool?

Mark the tool as needing approval, pause the run, and show the user the exact arguments and a plain summary of the action. Resume only if the user approves, and pass the decision back as a tool result. Store the approval with the arguments, so a changed argument needs a new approval.

## 120: Should a tool input be flat or nested?

Flat inputs are easier for models to fill in correctly, and they are easier to validate in strict mode. Nest only when the data is truly nested, such as line items on an invoice. Keep nesting to two levels where possible, and describe each nested object in its own description.

## 121: How do you use discriminated unions for tool arguments, and what is the risk?

A discriminated union lets one tool accept several shapes, each chosen by a tag field. Zod's `discriminatedUnion` builds this and converts to JSON Schema with `anyOf` or `oneOf`. The risk is that some strict modes and some models handle unions less reliably than flat objects. Test the exact schema with the model you use, and fall back to a flat object with an enum if the union causes errors.

## 122: How do you keep one tool schema working across Anthropic and OpenAI?

Keep the schema to the common subset: objects with `additionalProperties: false`, all fields in `required`, nullable optional fields and simple enums. Store one canonical schema in your code and map it to each provider's field names. Test each provider with the same eval set, because the models can differ in how they fill in fields.

```js
function toAnthropicTool(def) {
  return {
    name: def.name,
    description: def.description,
    input_schema: def.schema,
    strict: true,
  };
}

function toOpenAITool(def) {
  return {
    type: "function",
    name: def.name,
    description: def.description,
    parameters: def.schema,
    strict: true,
  };
}
```

## 123: When should the final answer be a structured output instead of a tool call?

Use a structured output when the goal is a fixed JSON shape for your app, such as a classification or an extracted record, and no action follows. Use a tool call when the model must act on the world, such as sending a message or saving a record. Mixing the two, with a "final_answer" tool, can work, but it adds one more call and one more schema to maintain.

## 124: How do you design a tool that returns partial results?

Return the items that succeeded along with a list of the ones that failed and why. Include a continuation token so the model can retry only the failed part. Set a clear `complete: false` flag so the model does not present partial data as the full answer.

## 125: How do you manage context in a long agent run with many tool results?

Summarize old tool results into short notes that keep the IDs and facts the agent still needs, and drop the raw payloads. Keep the most recent results in full, because the model is most likely to use them. Store large results outside the context, and return a handle the model can ask for when it needs the details.

## 126: How do you remove old tool results from a conversation safely?

Replace a result you no longer need with a short placeholder that keeps the key facts, such as "order ORD-10442 shipped on Dec 8." Never remove a `tool_result` while its `tool_use` block is still in the history, because the API requires them to pair up. Remove or replace the content of the result block, and keep the block with its `tool_use_id`.

## 127: How do you trace tool calls in production?

Create a span for each tool call with the tool name, the duration, the status and the error type. Link the span to the model call that asked for it. OpenTelemetry's generative AI semantic conventions define attribute names for model and tool spans, so your traces can be read by standard tools. Keep sensitive arguments out of the trace or mask them.

## 128: What is trajectory evaluation for agents?

Trajectory evaluation checks the path the agent took, not only the final answer. It looks at which tools were called, in what order, how many steps were used and whether any call was wasteful or repeated. A right answer reached by a bad path can still show a tool design problem, such as an unclear name that forces extra searches.

## 129: How do you build a small tool eval harness in Node.js?

Keep the cases in a JSON or JS file, run the agent for each case with the real model, record the tool calls, and score them with code checks. Save each run's transcript. Run the cases in a fixed order with a seed or low temperature where the API allows it, and report pass rates by tool, not only by case.

```js
import { runAgent } from "./agent.js";
import { cases } from "./cases.js";

const results = [];
for (const c of cases) {
  const run = await runAgent({ prompt: c.prompt, tools: c.tools ?? allTools });
  const calledNames = run.toolCalls.map((t) => t.name);
  const pass =
    (c.expectTool === null && calledNames.length === 0) ||
    (c.expectTool !== null &&
      calledNames.includes(c.expectTool) &&
      (!c.expectArgs ||
        c.expectArgs(
          run.toolCalls.find((t) => t.name === c.expectTool).input,
        )));
  results.push({ id: c.id, pass, calledNames });
}
console.table(results.map(({ id, pass }) => ({ id, pass })));
```

## 130: How do you keep tool evals stable when the real API is flaky?

Record the responses from the external API once and replay them for each eval run, so failures come from the agent and not from the network. Separate the replay tests, which run on every change, from a smaller live suite that runs on a schedule. Track the live suite's failures separately, because they tell you about the upstream service too.

## 131: How do you measure what a tool definition costs?

Count the tokens of the tools block with the provider's token counting endpoint or with a local tokenizer that is close enough for estimates. Compare the total with and without each tool, and multiply by the number of calls per session. Cut descriptions and examples that do not change the model's choices, and keep the ones that prevent wrong calls.

## 132: How do you A/B test a tool description?

Keep the eval cases fixed, run the old and new description on the same cases, and compare the pass rate, the number of wrong tool choices and the number of retries. Use enough runs per case to see a real difference, because model output varies from run to run. Ship the change only if the eval improves and no other tool gets worse.

## 133: What risks come from wrong MCP annotations?

Clients may trust annotations to decide when to ask for approval. A tool marked `readOnlyHint: true` that actually writes data can run without the user seeing a prompt. Annotations are hints, so set them to match the real behavior and test them. Enforce the real permissions on the server, because a hint cannot stop a misbehaving client.

## 134: How do outputSchema and structuredContent help MCP tools?

A tool can declare an `outputSchema` for its result, and return the data in `structuredContent` that matches it. Clients can then parse the result as typed data. Keep a text version in the `content` field too, so clients that do not read structured output still get the information. Validate the structured data on the server before you return it.

## 135: How do you version an MCP tool across clients that cache tool lists?

Clients may cache `tools/list` results, so a changed schema can break an old client. Add new tools instead of changing old ones, and keep old inputs working. If you must change an input, accept both forms for a period and log which form each client uses. The MCP server can send a `notifications/tools/list_changed` notification when its list changes, if the server declares that capability.

## 136: How do you design tools that work with several models?

Use plain names, simple types and short descriptions, and avoid features that only one provider supports. Check the eval results per model, since a schema that one model fills in well may trip another. Keep provider-specific options in the adapter layer, not in the tool definition itself.

## 137: How do you expose one agent as a tool for another agent?

Wrap the sub-agent in a tool with a narrow input, such as a task string and a few fields, and a short output, such as a summary and a status. Do not pass the full parent conversation. Set a step limit and a timeout for the sub-agent, and return its failures as tool errors so the parent can decide what to do next.

## 138: What should a tool that calls another model return?

Return a fixed shape with the answer, a confidence or status field and the sources used, not the raw model text. Cap the length, because a long model answer becomes a long tool result. Validate the shape in code, since the inner model can also return a malformed answer.

## 139: How do you design a batch tool that works on many items?

Accept an array of items with a maximum size, and return one result per item with its own status. A failed item should not fail the batch unless the whole call is invalid. Include the item ID in each result, so the model can match results to its inputs.

```js
// Result shape for a batch tool
const batchResult = {
  results: [
    { id: "ORD-10442", ok: true, status: "refunded" },
    {
      id: "ORD-10443",
      ok: false,
      error: "Order is older than 90 days. Refunds are not allowed.",
    },
  ],
  succeeded: 1,
  failed: 1,
};
```

## 140: How do you make a batch write idempotent when some items succeed and some fail?

Give each item its own idempotency key, derived from the batch ID and the item ID. On retry, the tool skips items that already succeeded and runs only the rest. Return the stored result for the completed items, so the model sees the full picture without duplicate effects.

## 141: When should you expose data as an MCP resource instead of a tool?

Use a resource for data the client or user chooses to include, such as a file, a document or a record that the app selects. Use a tool when the model should decide to fetch data during its reasoning, or when the call has parameters that vary. Prompts are for reusable instructions the user picks. Choosing well keeps the model's tool list short.

## 142: How do you report progress from a long MCP tool?

MCP supports progress notifications that a client can show to the user while a request runs. The client sends a progress token in the request, and the server sends notifications that carry it. Use this for long calls, and still set a timeout so a stuck call ends. Check the current MCP spec for the exact message shapes before you rely on them.

## 143: How do you return a very large file from a tool?

Store the file outside the context, such as in object storage, and return a short handle with its size, type and a summary. Give a second tool that reads a range or a page of the file when the model needs it. This keeps the context small and lets the model work with the parts it needs.

## 144: How do you design a search tool that returns useful snippets?

Return the matching title, a short snippet around the match, the ID and a score or rank. Limit the snippet length and the number of results. Add a parameter for the fields to search and a date range, so the model can narrow a broad query. Tell the model in the description how to refine a search with no results.

## 145: How should tools handle time-sensitive data?

Return the timestamp of the data with an explicit timezone, and say how old the data may be. A price or stock level without a time can look current when it is not. If the tool reads cached data, return the cache time. The model can then say "as of 10:00 UTC" to the user instead of stating an old value as fact.

## 146: How do you detect an agent that keeps calling the same tool in a loop?

Track each tool call by its name and a hash of its normalized arguments. If the same call repeats more than a set number of times, stop the loop or return a message that tells the model the call already failed. Also watch for a run that calls many tools without any progress. Log these cases, because they often point to an unclear error or an empty result.

```js
const seen = new Map();

function checkRepeat(name, input, limit = 3) {
  const key = name + ":" + JSON.stringify(input);
  const count = (seen.get(key) ?? 0) + 1;
  seen.set(key, count);
  return count > limit;
}
```

## 147: What should you check when you review a PR that adds or changes a tool?

Check the name and description for clarity and for overlap with existing tools. Check that every parameter has a description, a type and a clear unit, and that write tools have idempotency and permission checks. Check the error messages for a next step, the response size and the snapshot and eval updates. Ask whether the tool really needs to exist or whether an existing one can be extended.

## 148: How do you version error codes so that agents and evals do not break?

Treat error codes and their meaning as a public contract. Add new codes instead of renaming old ones, and document what each code means and whether it is retryable. Keep the human-readable text separate from the code, so you can improve the wording without breaking code that checks the type. Test the codes in your eval suite.

## 149: An agent keeps passing the wrong order ID to a tool. How do you diagnose and fix it?

First read the logs and the transcripts to see where the wrong ID came from, such as a guess, a stale value from an earlier turn or a mix-up between two similar IDs. Then check whether the description and the parameter name say what kind of ID it is. Fix the source by adding a search tool that returns the right ID, adding a format pattern, and including an example. Add an eval case that covers the mix-up and check that it passes.

## 150: How would you design the tool set for a customer support agent with refunds?

Start with read tools for the order, the customer and the policy, and keep them broad enough to answer most questions. Add one refund tool with a clear amount limit, an idempotency key and a rule check in code that blocks refunds outside policy. Require human approval for refunds above a threshold, and return clear errors that tell the agent when the policy blocks an action. Scope each tool's credentials to the support role, log every call and build an eval set that includes refund requests, edge cases and requests the agent should refuse.
