# OpenAI Responses API Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about the OpenAI Responses API (`POST /v1/responses`): 50 easy, 50 moderate and 50 advanced. The code examples use the official `openai` package for Node.js and the current `client.responses` methods. Model IDs, prices, limits and tool names change often, so check the OpenAI docs before you rely on a detail. Model IDs in the examples come from an environment variable, so the code does not depend on one model name.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the OpenAI Responses API?](#1-what-is-the-openai-responses-api)
- [2: How do you install the SDK and create a client in Node.js?](#2-how-do-you-install-the-sdk-and-create-a-client-in-nodejs)
- [3: How do you make a basic request with the Responses API?](#3-how-do-you-make-a-basic-request-with-the-responses-api)
- [4: What is the input parameter?](#4-what-is-the-input-parameter)
- [5: What does the instructions parameter do?](#5-what-does-the-instructions-parameter-do)
- [6: What is output_text?](#6-what-is-output_text)
- [7: What is the output array?](#7-what-is-the-output-array)
- [8: What is a message output item?](#8-what-is-a-message-output-item)
- [9: How does store work?](#9-how-does-store-work)
- [10: What is previous_response_id?](#10-what-is-previous_response_id)
- [11: What is the Conversations API?](#11-what-is-the-conversations-api)
- [12: What is the difference between previous_response_id and conversation?](#12-what-is-the-difference-between-previous_response_id-and-conversation)
- [13: Which parameter sets the model?](#13-which-parameter-sets-the-model)
- [14: What built-in tools does the Responses API offer?](#14-what-built-in-tools-does-the-responses-api-offer)
- [15: How do you turn on web search?](#15-how-do-you-turn-on-web-search)
- [16: What does file search need?](#16-what-does-file-search-need)
- [17: What is the code interpreter tool?](#17-what-is-the-code-interpreter-tool)
- [18: What is function calling in the Responses API?](#18-what-is-function-calling-in-the-responses-api)
- [19: How do you send a function result back to the model?](#19-how-do-you-send-a-function-result-back-to-the-model)
- [20: What is the difference between id and call_id on a function call?](#20-what-is-the-difference-between-id-and-call_id-on-a-function-call)
- [21: What is text.format used for?](#21-what-is-textformat-used-for)
- [22: What is the reasoning parameter?](#22-what-is-the-reasoning-parameter)
- [23: What is a reasoning item?](#23-what-is-a-reasoning-item)
- [24: How do you stream a response?](#24-how-do-you-stream-a-response)
- [25: What is background mode?](#25-what-is-background-mode)
- [26: What does the truncation parameter do?](#26-what-does-the-truncation-parameter-do)
- [27: What are the usage fields on a response?](#27-what-are-the-usage-fields-on-a-response)
- [28: What is the status of a response?](#28-what-is-the-status-of-a-response)
- [29: How do you get a stored response again?](#29-how-do-you-get-a-stored-response-again)
- [30: How do you delete a stored response?](#30-how-do-you-delete-a-stored-response)
- [31: What is the metadata parameter?](#31-what-is-the-metadata-parameter)
- [32: What is tool_choice?](#32-what-is-tool_choice)
- [33: What does parallel_tool_calls do?](#33-what-does-parallel_tool_calls-do)
- [34: What is max_output_tokens?](#34-what-is-max_output_tokens)
- [35: What is the difference between a message item and a function_call item?](#35-what-is-the-difference-between-a-message-item-and-a-function_call-item)
- [36: What is a reasoning summary?](#36-what-is-a-reasoning-summary)
- [37: What is the image generation tool?](#37-what-is-the-image-generation-tool)
- [38: What is the remote MCP tool?](#38-what-is-the-remote-mcp-tool)
- [39: What is the computer use tool?](#39-what-is-the-computer-use-tool)
- [40: What is the shell tool?](#40-what-is-the-shell-tool)
- [41: What is service_tier?](#41-what-is-service_tier)
- [42: What is the prompt parameter?](#42-what-is-the-prompt-parameter)
- [43: How do you set the API key in a Node.js app?](#43-how-do-you-set-the-api-key-in-a-nodejs-app)
- [44: What is the streaming helper in the SDK?](#44-what-is-the-streaming-helper-in-the-sdk)
- [45: What errors does the SDK throw?](#45-what-errors-does-the-sdk-throw)
- [46: What is the include parameter?](#46-what-is-the-include-parameter)
- [47: What is encrypted reasoning?](#47-what-is-encrypted-reasoning)
- [48: What happened to the Assistants API?](#48-what-happened-to-the-assistants-api)
- [49: Is Chat Completions still supported?](#49-is-chat-completions-still-supported)
- [50: What is the difference between a response ID and a conversation ID?](#50-what-is-the-difference-between-a-response-id-and-a-conversation-id)

### Moderate Questions (51-100)

- [51: How do you migrate a Chat Completions call to the Responses API?](#51-how-do-you-migrate-a-chat-completions-call-to-the-responses-api)
- [52: Which Chat Completions features do not map one to one?](#52-which-chat-completions-features-do-not-map-one-to-one)
- [53: How do you pass an image to the model?](#53-how-do-you-pass-an-image-to-the-model)
- [54: How do you pass a PDF or other file to the model?](#54-how-do-you-pass-a-pdf-or-other-file-to-the-model)
- [55: How do you run a tool loop until the model finishes?](#55-how-do-you-run-a-tool-loop-until-the-model-finishes)
- [56: How do you parse structured output with the SDK helper?](#56-how-do-you-parse-structured-output-with-the-sdk-helper)
- [57: What happens when the model refuses a request?](#57-what-happens-when-the-model-refuses-a-request)
- [58: Why must strict JSON schemas list every property?](#58-why-must-strict-json-schemas-list-every-property)
- [59: How do you use prompt caching with the Responses API?](#59-how-do-you-use-prompt-caching-with-the-responses-api)
- [60: What is the difference between instructions and a developer message?](#60-what-is-the-difference-between-instructions-and-a-developer-message)
- [61: How does previous_response_id interact with instructions?](#61-how-does-previous_response_id-interact-with-instructions)
- [62: How do you handle the timeout and retries in the SDK?](#62-how-do-you-handle-the-timeout-and-retries-in-the-sdk)
- [63: How do you make a request safe to retry?](#63-how-do-you-make-a-request-safe-to-retry)
- [64: How do you pass a custom metadata tag for analytics?](#64-how-do-you-pass-a-custom-metadata-tag-for-analytics)
- [65: What is the input shape of a previous tool output in a stored chain?](#65-what-is-the-input-shape-of-a-previous-tool-output-in-a-stored-chain)
- [66: How do you stream function call arguments?](#66-how-do-you-stream-function-call-arguments)
- [67: What events does a streamed reply send?](#67-what-events-does-a-streamed-reply-send)
- [68: How do you stop a streamed response early?](#68-how-do-you-stop-a-streamed-response-early)
- [69: What is the cancel call for background responses?](#69-what-is-the-cancel-call-for-background-responses)
- [70: How do you resume a background stream?](#70-how-do-you-resume-a-background-stream)
- [71: What is a sequence number in streaming?](#71-what-is-a-sequence-number-in-streaming)
- [72: How do you use the reasoning effort setting in a real app?](#72-how-do-you-use-the-reasoning-effort-setting-in-a-real-app)
- [73: What are reasoning tokens and how are they billed?](#73-what-are-reasoning-tokens-and-how-are-they-billed)
- [74: How do you keep reasoning items when you use store false?](#74-how-do-you-keep-reasoning-items-when-you-use-store-false)
- [75: How do you choose between store true and store false?](#75-how-do-you-choose-between-store-true-and-store-false)
- [76: How do you use file search with a vector store in code?](#76-how-do-you-use-file-search-with-a-vector-store-in-code)
- [77: How do you read file search citations?](#77-how-do-you-read-file-search-citations)
- [78: How do you control the web search tool?](#78-how-do-you-control-the-web-search-tool)
- [79: How do you give the code interpreter a file to work on?](#79-how-do-you-give-the-code-interpreter-a-file-to-work-on)
- [80: How do you limit which MCP tools the model can call?](#80-how-do-you-limit-which-mcp-tools-the-model-can-call)
- [81: How do you handle an approval request from an MCP tool?](#81-how-do-you-handle-an-approval-request-from-an-mcp-tool)
- [82: What is the image generation tool's output?](#82-what-is-the-image-generation-tools-output)
- [83: How do you check which built-in tools the model used?](#83-how-do-you-check-which-built-in-tools-the-model-used)
- [84: What does tool_choice do with built-in tools?](#84-what-does-tool_choice-do-with-built-in-tools)
- [85: How do you use allowed_tools to limit the tool list?](#85-how-do-you-use-allowed_tools-to-limit-the-tool-list)
- [86: What is the difference between the tools array and tool_choice?](#86-what-is-the-difference-between-the-tools-array-and-tool_choice)
- [87: How do you set a system style for a long conversation?](#87-how-do-you-set-a-system-style-for-a-long-conversation)
- [88: How do you handle an incomplete response?](#88-how-do-you-handle-an-incomplete-response)
- [89: How do you handle a failed response?](#89-how-do-you-handle-a-failed-response)
- [90: How do you count tokens before you send a request?](#90-how-do-you-count-tokens-before-you-send-a-request)
- [91: How do you set up a stored prompt in the dashboard and use it?](#91-how-do-you-set-up-a-stored-prompt-in-the-dashboard-and-use-it)
- [92: How does the Responses API handle long chats?](#92-how-does-the-responses-api-handle-long-chats)
- [93: What is context management in the Responses API?](#93-what-is-context-management-in-the-responses-api)
- [94: How do you keep a Conversation object in step with a chat UI?](#94-how-do-you-keep-a-conversation-object-in-step-with-a-chat-ui)
- [95: How do you run two requests in parallel on one client?](#95-how-do-you-run-two-requests-in-parallel-on-one-client)
- [96: How do you use the Batch API with Responses?](#96-how-do-you-use-the-batch-api-with-responses)
- [97: How do you test code that calls the Responses API?](#97-how-do-you-test-code-that-calls-the-responses-api)
- [98: How do you log the requests safely?](#98-how-do-you-log-the-requests-safely)
- [99: What is the difference between a streamed and a non-streamed response in terms of cost?](#99-what-is-the-difference-between-a-streamed-and-a-non-streamed-response-in-terms-of-cost)
- [100: How do you migrate an Assistants API app to Responses?](#100-how-do-you-migrate-an-assistants-api-app-to-responses)

### Advanced Questions (101-150)

- [101: How does the Responses API differ from a stateless call in terms of what is billed?](#101-how-does-the-responses-api-differ-from-a-stateless-call-in-terms-of-what-is-billed)
- [102: Why must reasoning items be passed back in a tool loop?](#102-why-must-reasoning-items-be-passed-back-in-a-tool-loop)
- [103: How would you design a multi-turn agent with the Responses API?](#103-how-would-you-design-a-multi-turn-agent-with-the-responses-api)
- [104: How do you make a long-running job survive a server restart?](#104-how-do-you-make-a-long-running-job-survive-a-server-restart)
- [105: What are the trade-offs of background mode?](#105-what-are-the-trade-offs-of-background-mode)
- [106: How do you resume a stream after a network drop?](#106-how-do-you-resume-a-stream-after-a-network-drop)
- [107: How do you make the SDK streaming helper handle tool calls?](#107-how-do-you-make-the-sdk-streaming-helper-handle-tool-calls)
- [108: How do you guard against prompt injection from tool results?](#108-how-do-you-guard-against-prompt-injection-from-tool-results)
- [109: What are the security risks of the remote MCP tool?](#109-what-are-the-security-risks-of-the-remote-mcp-tool)
- [110: How do you secure the shell tool and computer use?](#110-how-do-you-secure-the-shell-tool-and-computer-use)
- [111: How do you choose between truncation and summarization for long chats?](#111-how-do-you-choose-between-truncation-and-summarization-for-long-chats)
- [112: What causes a 400 error on a chained request with tool outputs?](#112-what-causes-a-400-error-on-a-chained-request-with-tool-outputs)
- [113: How do you handle rate limits at scale?](#113-how-do-you-handle-rate-limits-at-scale)
- [114: What is the cost of web search and other built-in tools?](#114-what-is-the-cost-of-web-search-and-other-built-in-tools)
- [115: How do you estimate the cost of a request before it runs?](#115-how-do-you-estimate-the-cost-of-a-request-before-it-runs)
- [116: How does prompt caching affect the design of a prompt?](#116-how-does-prompt-caching-affect-the-design-of-a-prompt)
- [117: How do you version prompts and tools in production?](#117-how-do-you-version-prompts-and-tools-in-production)
- [118: How do you evaluate the quality of responses over time?](#118-how-do-you-evaluate-the-quality-of-responses-over-time)
- [119: What is the difference between store false and zero data retention?](#119-what-is-the-difference-between-store-false-and-zero-data-retention)
- [120: How do you handle personal data in the input and output?](#120-how-do-you-handle-personal-data-in-the-input-and-output)
- [121: How does the Conversations API scale for many users?](#121-how-does-the-conversations-api-scale-for-many-users)
- [122: What is the risk of sharing one response chain between users?](#122-what-is-the-risk-of-sharing-one-response-chain-between-users)
- [123: How do you make a Responses integration testable in CI?](#123-how-do-you-make-a-responses-integration-testable-in-ci)
- [124: How do you migrate a stateful Assistants app without downtime?](#124-how-do-you-migrate-a-stateful-assistants-app-without-downtime)
- [125: What is the main design decision when choosing previous_response_id, conversations, or your own history?](#125-what-is-the-main-design-decision-when-choosing-previous_response_id-conversations-or-your-own-history)
- [126: How does the model decide to call a function?](#126-how-does-the-model-decide-to-call-a-function)
- [127: Why does strict mode matter for function arguments?](#127-why-does-strict-mode-matter-for-function-arguments)
- [128: How do you handle parallel function calls that depend on each other?](#128-how-do-you-handle-parallel-function-calls-that-depend-on-each-other)
- [129: What is the role of the call_id across a tool loop?](#129-what-is-the-role-of-the-call_id-across-a-tool-loop)
- [130: How does the Responses API internally represent a stream of events?](#130-how-does-the-responses-api-internally-represent-a-stream-of-events)
- [131: How do you design an event handler for a streamed reply with several item types?](#131-how-do-you-design-an-event-handler-for-a-streamed-reply-with-several-item-types)
- [132: What are the failure modes of a streamed response?](#132-what-are-the-failure-modes-of-a-streamed-response)
- [133: How do you keep the order of output when running tools in parallel?](#133-how-do-you-keep-the-order-of-output-when-running-tools-in-parallel)
- [134: How do you deal with very large tool outputs?](#134-how-do-you-deal-with-very-large-tool-outputs)
- [135: What is the risk of putting a whole document in every request?](#135-what-is-the-risk-of-putting-a-whole-document-in-every-request)
- [136: How do you map reasoning items to the next request when you do not use previous_response_id?](#136-how-do-you-map-reasoning-items-to-the-next-request-when-you-do-not-use-previous_response_id)
- [137: How do you make an agent loop observable?](#137-how-do-you-make-an-agent-loop-observable)
- [138: What happens to billing when a request is cancelled or the client disconnects?](#138-what-happens-to-billing-when-a-request-is-cancelled-or-the-client-disconnects)
- [139: How do you think about the upper bound of cost for an agent task?](#139-how-do-you-think-about-the-upper-bound-of-cost-for-an-agent-task)
- [140: How does the model's context window relate to the Responses API limits?](#140-how-does-the-models-context-window-relate-to-the-responses-api-limits)
- [141: How would you design a retry policy for the Responses API?](#141-how-would-you-design-a-retry-policy-for-the-responses-api)
- [142: What are the trade-offs of the Responses API for multi-provider apps?](#142-what-are-the-trade-offs-of-the-responses-api-for-multi-provider-apps)
- [143: How would you handle schema changes in a stored Structured Output?](#143-how-would-you-handle-schema-changes-in-a-stored-structured-output)
- [144: How does the Responses API deal with multiple modalities in one request?](#144-how-does-the-responses-api-deal-with-multiple-modalities-in-one-request)
- [145: What is the role of the instructions field with tools that have their own descriptions?](#145-what-is-the-role-of-the-instructions-field-with-tools-that-have-their-own-descriptions)
- [146: How do you test that a model respects a long instruction set?](#146-how-do-you-test-that-a-model-respects-a-long-instruction-set)
- [147: How do you handle the case where the model returns a valid answer that is wrong?](#147-how-do-you-handle-the-case-where-the-model-returns-a-valid-answer-that-is-wrong)
- [148: What are the design differences between a chat app and a background pipeline?](#148-what-are-the-design-differences-between-a-chat-app-and-a-background-pipeline)
- [149: How do you plan a migration from Chat Completions for a large codebase?](#149-how-do-you-plan-a-migration-from-chat-completions-for-a-large-codebase)
- [150: How would you explain the Responses API to a team that knows Chat Completions?](#150-how-would-you-explain-the-responses-api-to-a-team-that-knows-chat-completions)

---

# Easy Questions (1-50)

## 1: What is the OpenAI Responses API?

The Responses API is OpenAI's main endpoint for generating model output. You send an input and optional instructions to `POST /v1/responses`, and you get back a response object with an `output` array. It supports text, images, files, function calling, built-in tools, reasoning models, streaming and state across turns.

It is the endpoint OpenAI recommends for new projects. Chat Completions still works, but new features such as built-in tools and some reasoning features are built around Responses.

## 2: How do you install the SDK and create a client in Node.js?

Install the official package with `npm install openai`. Create a client once and reuse it. The client reads the `OPENAI_API_KEY` environment variable by default.

```js
import OpenAI from "openai";

const client = new OpenAI(); // uses process.env.OPENAI_API_KEY
```

## 3: How do you make a basic request with the Responses API?

Call `client.responses.create()` with a `model` and an `input`. The SDK sends the request to `POST /v1/responses` and returns the response object.

```js
import OpenAI from "openai";

const client = new OpenAI();

const response = await client.responses.create({
  model: process.env.OPENAI_MODEL,
  input: "Explain what a race condition is in two sentences.",
});

console.log(response.output_text);
```

## 4: What is the input parameter?

`input` is what you send to the model. It can be a plain string for a single user message, or an array of input items for a conversation, tool outputs or mixed content such as text and images. Each item has a `role` and `content` when it is a message.

```js
const response = await client.responses.create({
  model: process.env.OPENAI_MODEL,
  input: [
    { role: "user", content: "What is in this picture?" },
    {
      role: "user",
      content: [
        { type: "input_text", text: "Describe the main object." },
        { type: "input_image", image_url: "https://example.com/cat.png" },
      ],
    },
  ],
});
```

## 5: What does the instructions parameter do?

`instructions` holds the high level rules for the model, such as the tone, the role, or the output format. It applies to the current response only. If you use `previous_response_id`, the instructions from the earlier response are not carried over, so you must send them again when you need them.

## 6: What is output_text?

`output_text` is a helper property on the response object from the SDK. It joins the text parts of all the message items in `output` into one string. Use it when you only need the text. When the response has tool calls or reasoning items, you should read the `output` array instead.

## 7: What is the output array?

`output` is an array of typed items that the model produced. Common item types are `message`, `reasoning`, `function_call`, and built-in tool call items such as `web_search_call` or `file_search_call`. Your code reads this array to find tool calls that need an answer or to show what the model did.

## 8: What is a message output item?

A `message` item is a normal reply from the model. It has a `role` of `assistant` and a `content` array. The text parts inside it have type `output_text`. A structured reply or a refusal can also appear in this content array, so check the part type before you read it.

## 9: How does store work?

`store` tells OpenAI whether to save the response on the server so you can read it later. By default responses are stored and kept for 30 days, and you can see them in the dashboard logs. Set `store: false` when you do not want the response saved. Stored responses are needed for `previous_response_id`.

## 10: What is previous_response_id?

It is a parameter that links a new response to an earlier one. You pass the `id` of the earlier response, and OpenAI loads the earlier context for you, so you do not resend the whole conversation. Input tokens from the earlier turns are still billed on each call, so chaining does not make a long chat cheaper.

```js
const first = await client.responses.create({
  model: process.env.OPENAI_MODEL,
  input: "My name is Nino.",
});

const second = await client.responses.create({
  model: process.env.OPENAI_MODEL,
  previous_response_id: first.id,
  input: "What is my name?",
});
```

## 11: What is the Conversations API?

The Conversations API stores a persistent conversation object on the server. You create one with `client.conversations.create()` and pass its `id` in the `conversation` parameter of later responses. Responses made with the same conversation add their items to it, so you do not have to track response IDs yourself.

## 12: What is the difference between previous_response_id and conversation?

Both keep state across turns. `previous_response_id` chains one response to the one before it. The `conversation` parameter points to a stored conversation object that collects the items over time. The conversation approach fits long chats that you want to browse or reuse, while `previous_response_id` is a small way to chain a few turns.

## 13: Which parameter sets the model?

The `model` parameter sets which model handles the request, for example a GPT model ID from the OpenAI models page. Some features, such as some built-in tools or reasoning settings, only work with certain models. Read the model page before you pick one for a feature.

## 14: What built-in tools does the Responses API offer?

The main built-in tools are web search, file search, code interpreter, image generation, remote MCP servers, computer use and shell. You turn one on by adding it to the `tools` array. The model can call these tools on its own, and OpenAI runs them without any code from you.

## 15: How do you turn on web search?

Add `{ type: "web_search" }` to the `tools` array. The model decides when to search. The result comes back as a `web_search_call` item and the final answer in `output_text`, with citations in the annotations of the message.

```js
const response = await client.responses.create({
  model: process.env.OPENAI_MODEL,
  tools: [{ type: "web_search" }],
  input: "What changed in the latest Node.js LTS release?",
});

console.log(response.output_text);
```

## 16: What does file search need?

File search needs a vector store that holds your files. You add `{ type: "file_search", vector_store_ids: [...] }` to `tools`, and the model searches those files when it needs them. You create the vector store and upload the files first, through the Files and Vector Stores APIs.

## 17: What is the code interpreter tool?

Code interpreter lets the model write and run Python code in a sandbox. In the Responses API you add `{ type: "code_interpreter", container: { type: "auto" } }` to `tools`. The sandbox gets a container, and the model can read files you give it and return results such as charts or data files.

## 18: What is function calling in the Responses API?

Function calling lets the model ask your code to run a function. You describe the function in `tools` with `type: "function"`, a `name`, a `description` and a JSON Schema in `parameters`. The model does not run the function. It returns a `function_call` item with the arguments, and your code runs the function.

## 19: How do you send a function result back to the model?

Read the `function_call` items from `output`, run each function, and send a `function_call_output` item with the same `call_id` and the result as a string. Then call `responses.create()` again with `previous_response_id` set to the last response, and pass the outputs as `input`.

```js
const outputs = response.output
  .filter((item) => item.type === "function_call")
  .map((call) => ({
    type: "function_call_output",
    call_id: call.call_id,
    output: JSON.stringify({ tempC: 12 }),
  }));

const next = await client.responses.create({
  model: process.env.OPENAI_MODEL,
  previous_response_id: response.id,
  input: outputs,
  tools,
});
```

## 20: What is the difference between id and call_id on a function call?

The `id` identifies the item in the output list. The `call_id` ties a function call to its result. When you send back a `function_call_output`, you must use the `call_id` of the matching `function_call`, not its `id`.

## 21: What is text.format used for?

`text.format` sets the shape of the model output. Use `{ type: "json_schema", name, schema, strict: true }` to make the model return JSON that matches your schema. This is called Structured Outputs. It replaces the older `response_format` option that Chat Completions used.

## 22: What is the reasoning parameter?

The `reasoning` parameter controls how much work reasoning models do before they answer. The main setting is `reasoning: { effort: "low" }`, and the values allowed depend on the model, for example `low`, `medium` or `high`. Higher effort can give better answers on hard tasks, but it uses more reasoning tokens and takes longer.

## 23: What is a reasoning item?

A `reasoning` item is an output item that holds the model's reasoning for a turn. It can contain a summary of the reasoning and, when you ask for it, an encrypted copy of the reasoning. Reasoning items are part of the output, and you should keep them when you run a multi-step tool loop with a reasoning model.

## 24: How do you stream a response?

Set `stream: true`. The SDK then returns an async iterable of typed events. The text arrives in `response.output_text.delta` events, and the last event is `response.completed`. Read the `delta` field of the text events and print it as it comes in.

```js
const stream = await client.responses.create({
  model: process.env.OPENAI_MODEL,
  input: "Write a haiku about caching.",
  stream: true,
});

for await (const event of stream) {
  if (event.type === "response.output_text.delta") {
    process.stdout.write(event.delta);
  }
}
```

## 25: What is background mode?

Background mode runs a long request on OpenAI's side, so your HTTP call does not need to stay open. You set `background: true` in the create call, and the response starts with the `queued` or `in_progress` status. You then poll with `client.responses.retrieve(id)` until it reaches a final status such as `completed`.

## 26: What does the truncation parameter do?

`truncation` decides what happens when the input is longer than the model's context window. The value `"auto"` drops the oldest items so the request fits. The value `"disabled"` is the default, and it makes the request fail with an error instead of dropping anything. Set `"auto"` only when losing older context is acceptable.

## 27: What are the usage fields on a response?

Each response has a `usage` object with `input_tokens`, `output_tokens` and `total_tokens`. The output count includes reasoning tokens for reasoning models, and the input details can show how many tokens came from the cache. Log these fields so you can track cost per request.

## 28: What is the status of a response?

`status` tells you where the response is in its life cycle. The common values are `completed`, `failed`, `in_progress`, `queued`, `incomplete` and `cancelled`. When the status is `incomplete`, the `incomplete_details` field tells you why, for example because the output hit the token limit.

## 29: How do you get a stored response again?

Call `client.responses.retrieve(response.id)`. This works only for responses saved with `store` set to true, and background responses that you poll this way. The result is the same response object you got from `create`, with its latest status.

## 30: How do you delete a stored response?

Call `client.responses.delete(response.id)`. It removes the stored response from OpenAI. Use it when you have to remove user data on request. Deleting a response does not change what you already saved on your own side.

## 31: What is the metadata parameter?

`metadata` is a set of key and value string pairs you attach to a response, such as a user ID or a job name. It is useful for filtering and tracing in logs. Keep it small, and do not put secrets or personal data in it.

## 32: What is tool_choice?

`tool_choice` controls whether the model may use tools. The value `"auto"` lets the model decide, `"none"` blocks tool use, and `"required"` forces a tool call. You can also name one function or built-in tool to force it. Use it when you want a fixed step in a pipeline, such as always calling a function that extracts data.

## 33: What does parallel_tool_calls do?

`parallel_tool_calls` tells the model whether it may return several function calls in one turn. When it is `true`, the model can ask for many tools at once, and your code should run them and send all the outputs back in one request. Set it to `false` when the calls must run one at a time.

## 34: What is max_output_tokens?

`max_output_tokens` sets an upper limit on the number of tokens the model may produce in one response. For reasoning models, the limit also covers the reasoning tokens. If the limit is reached, the response has an `incomplete` status, so set it high enough for the reasoning plus the answer.

## 35: What is the difference between a message item and a function_call item?

A `message` item is text meant for the user. A `function_call` item is a request from the model for your code to run a function, and it has a `name` and JSON `arguments`. A typical reply can contain both, so loop over the whole output array rather than reading only `output_text`.

## 36: What is a reasoning summary?

A reasoning summary is a short text description of what the model thought about, returned in the reasoning item. You ask for it with the `reasoning` parameter, for example `reasoning: { effort: "medium", summary: "auto" }`. It helps you show progress to users. It is a summary, not the full reasoning, and the full reasoning is not returned in plain text.

## 37: What is the image generation tool?

The image generation tool lets the model create or edit images inside a response. You add `{ type: "image_generation" }` to `tools`, and the result comes back as an `image_generation_call` item that contains the image data. The model decides when to make an image, based on the prompt.

## 38: What is the remote MCP tool?

Remote MCP support lets the model call tools on a Model Context Protocol server that runs on a remote URL. You add a `tools` entry with `type: "mcp"`, a `server_label`, a `server_url` and a `require_approval` setting. The model then sees the server's tools and can call them without any code of yours.

## 39: What is the computer use tool?

Computer use lets a model control a computer screen by reading screenshots and returning actions such as clicks and typing. In the Responses API it is a built-in tool, and your code runs each action in a real or virtual environment. It needs careful sandboxing, because the model can act on whatever the environment allows.

## 40: What is the shell tool?

The shell tool lets the model propose shell commands, which your code runs in an environment you control. The model returns a `shell_call` item with the commands, and you send back the output. Treat it like any command execution: restrict the environment, and check the commands before you run them when the input comes from users.

## 41: What is service_tier?

`service_tier` picks the processing tier for a request, such as the standard tier or a priority or flex tier where OpenAI offers them. Each tier has its own price and speed. Check the pricing page for the tiers your account can use, because they differ by model.

## 42: What is the prompt parameter?

The `prompt` parameter points to a prompt template that you saved in the OpenAI dashboard. You pass its `id`, an optional `version`, and a `variables` object that fills in the placeholders. It lets you change a prompt in the dashboard without changing your code.

```js
const response = await client.responses.create({
  model: process.env.OPENAI_MODEL,
  prompt: {
    id: process.env.PROMPT_ID,
    variables: { customer_name: "Ana" },
  },
});
```

## 43: How do you set the API key in a Node.js app?

Set the `OPENAI_API_KEY` environment variable on the server, and the SDK reads it when you create the client. You can also pass `apiKey` to the constructor, but do not hard code it in source files. Never send the key to the browser, because anyone can read it there.

## 44: What is the streaming helper in the SDK?

The SDK has `client.responses.stream()`, a helper that wraps the stream for you. It emits named events for text and tools, and it has a `finalResponse()` method that returns the full response when the stream ends. It saves you from handling every raw event type yourself.

## 45: What errors does the SDK throw?

The SDK throws typed error classes that extend `OpenAI.APIError`, such as `BadRequestError`, `AuthenticationError`, `RateLimitError` and `InternalServerError`. Each one has a `status` field. Check the class with `instanceof` and handle rate limits with a retry and backoff.

## 46: What is the include parameter?

`include` asks the API to add extra fields to the response. One common value is `"reasoning.encrypted_content"`, which returns the encrypted reasoning in reasoning items. Other values add data such as file search results or web search sources. You list the values you want in an array.

## 47: What is encrypted reasoning?

Encrypted reasoning is an opaque copy of a model's reasoning that OpenAI returns in the reasoning item when you set `include` to `"reasoning.encrypted_content"`. You can send it back in a later request without storing it on your side. It is the way to keep reasoning across turns when you use `store: false`, for example for zero data retention setups.

## 48: What happened to the Assistants API?

The Assistants API was a separate API with threads and runs. OpenAI deprecated it and set its shutdown for August 26, 2026. It no longer works in December 2026, so new work should use the Responses API. Existing Assistants code needs to move to Responses and the Conversations API.

## 49: Is Chat Completions still supported?

Yes. `POST /v1/chat/completions` still works and many apps still use it. It takes `messages` and returns `choices`. New features and built-in tools are built for the Responses API, so OpenAI recommends Responses for new code.

## 50: What is the difference between a response ID and a conversation ID?

A response ID, such as one that starts with `resp_`, names one response object. A conversation ID names a stored conversation that can hold items from many responses. You use the response ID for `previous_response_id` and retrieval, and the conversation ID for the `conversation` parameter.

# Moderate Questions (51-100)

## 51: How do you migrate a Chat Completions call to the Responses API?

Rename `messages` to `input` and move any system message to `instructions`. Change `max_tokens` or `max_completion_tokens` to `max_output_tokens`, and move `response_format` to `text.format`. Read the answer from `output_text` instead of `choices[0].message.content`.

```js
// Chat Completions
const chat = await client.chat.completions.create({
  model,
  messages: [
    { role: "system", content: "Be brief." },
    { role: "user", content: "Hi" },
  ],
});
const text = chat.choices[0].message.content;

// Responses
const response = await client.responses.create({
  model,
  instructions: "Be brief.",
  input: "Hi",
});
const same = response.output_text;
```

## 52: Which Chat Completions features do not map one to one?

The `n` parameter for several answers has no Responses equivalent, so you send one request per answer. Streaming events have different names, so the old `delta` parsing must change. Some parameters, such as `logprobs` details or the old function `functions` field, were renamed or replaced with `tools`. Test each parameter you use rather than assuming a direct match.

## 53: How do you pass an image to the model?

Add an `input_image` part to a user message. You can pass a public URL, or a base64 data URL such as `data:image/png;base64,...`. The `detail` setting can be `low`, `high` or `auto`, and a higher detail costs more input tokens.

```js
const response = await client.responses.create({
  model,
  input: [
    {
      role: "user",
      content: [
        { type: "input_text", text: "What does this chart show?" },
        { type: "input_image", image_url: dataUrl, detail: "auto" },
      ],
    },
  ],
});
```

## 54: How do you pass a PDF or other file to the model?

Upload the file with `client.files.create({ file, purpose: "user_data" })`, then pass its `file_id` in an `input_file` part. You can also send a base64 `file_data` string for a small file. The file goes into the model's context, so large files use many input tokens.

## 55: How do you run a tool loop until the model finishes?

Call `responses.create()`, check the output for `function_call` items, run them and send the outputs back. Repeat until the response has no function calls, then read `output_text`. Put a maximum number of loops in the code, so a model that keeps calling tools cannot run forever.

```js
async function run(input, tools, maxSteps = 5) {
  let response = await client.responses.create({ model, input, tools });

  for (let step = 0; step < maxSteps; step++) {
    const calls = response.output.filter(
      (item) => item.type === "function_call",
    );
    if (calls.length === 0) return response.output_text;

    const outputs = await Promise.all(calls.map(runTool));
    response = await client.responses.create({
      model,
      previous_response_id: response.id,
      input: outputs,
      tools,
    });
  }
  throw new Error("Tool loop did not finish");
}
```

Here `runTool` is your own function that takes a `function_call` item and returns a `function_call_output` item.

## 56: How do you parse structured output with the SDK helper?

The `openai/helpers/zod` module has `zodTextFormat`, which turns a Zod schema into the `text.format` value. The SDK then gives you a `parsed` field on the output. This keeps the type and the schema in one place.

```js
import OpenAI from "openai";
import { zodTextFormat } from "openai/helpers/zod";
import { z } from "zod";

const client = new OpenAI();

const Person = z.object({ name: z.string(), age: z.number().int() });

const response = await client.responses.parse({
  model,
  input: "Extract: Ana is 31.",
  text: { format: zodTextFormat(Person, "person") },
});

console.log(response.output_parsed);
```

## 57: What happens when the model refuses a request?

With Structured Outputs, a refusal can come back as a content part of type `refusal` instead of `output_text`. Your code should check for it before it parses the JSON. If you read `output_text` and parse it, a refusal gives you text that is not valid JSON.

## 58: Why must strict JSON schemas list every property?

In strict mode, the schema must set `additionalProperties: false` on each object, and every property must be listed in `required`. An optional field is written as a union with `null`, for example `type: ["string", "null"]`. These rules let the model follow the schema without skipping fields.

## 59: How do you use prompt caching with the Responses API?

Prompt caching happens on OpenAI's side when the start of the prompt matches a recent request. Put the stable parts first, such as long instructions and tool definitions, and put user-specific text at the end. You can also set `prompt_cache_key` to help route similar requests to the same cache. Check `usage.input_tokens_details.cached_tokens` to see whether it worked.

## 60: What is the difference between instructions and a developer message?

In the input array, a message with `role: "developer"` is an instruction message that you add at a point in the conversation. The `instructions` parameter is a single block that applies to the response, and it is not stored with the conversation in the same way. Use `instructions` for the main system rules of a request, and developer messages for rules that come in the middle of a chat.

## 61: How does previous_response_id interact with instructions?

Each response has its own instructions. When you chain responses, the new response does not inherit the old `instructions`. Send the instructions again on every request that needs them. A common bug is setting them only on the first turn and then wondering why the model drifts.

## 62: How do you handle the timeout and retries in the SDK?

The SDK has a `timeout` option and a `maxRetries` option, and it retries some failures such as 408, 409, 429 and 5xx errors with backoff. You can set them when you create the client or per request. Long reasoning calls may need a higher timeout, or background mode.

```js
const client = new OpenAI({ timeout: 120_000, maxRetries: 3 });
```

## 63: How do you make a request safe to retry?

Use the `Idempotency-Key` header through the SDK's `headers` option or per request options, so a retried create call does not run twice when the first one timed out on your side. Keep the same key for the same logical request. Without it, a timeout can leave you with two stored responses and two charges.

## 64: How do you pass a custom metadata tag for analytics?

Set `metadata` with a few string values, such as `{ feature: "ticket-summary", tenant: "acme" }`. You can search logs by it in the dashboard. Metadata is for tracking, so do not store prompts or secrets there.

## 65: What is the input shape of a previous tool output in a stored chain?

When you chain with `previous_response_id`, you send only the new items in `input`, such as the `function_call_output` items. You do not resend the earlier calls, because the server already has them from the stored response. If you use `store: false`, you must send the earlier items again, including reasoning items.

## 66: How do you stream function call arguments?

Listen for `response.function_call_arguments.delta` to get the JSON text of the arguments as it is generated. The `response.function_call_arguments.done` event has the full arguments once they are complete. Parse the arguments only after the done event, because partial JSON cannot be parsed.

## 67: What events does a streamed reply send?

A typical stream starts with `response.created` and `response.in_progress`, then sends output item events such as `response.output_item.added`, text events such as `response.output_text.delta` and `response.output_text.done`, and finally `response.completed`. A failed run sends `response.failed`, and an incomplete one sends `response.incomplete`. Handle the error event too.

## 68: How do you stop a streamed response early?

Break out of the `for await` loop, or call `abort()` on the controller that you passed to the request. Stopping the stream on your side does not always stop the model's work on OpenAI's side, and the response may still be billed for the tokens it made. For background responses, call `client.responses.cancel(id)`.

## 69: What is the cancel call for background responses?

`client.responses.cancel(id)` asks OpenAI to stop a background response that is queued or in progress. A response that has already completed cannot be cancelled. Check the status after you cancel, because it can still finish before the stop takes effect.

## 70: How do you resume a background stream?

Start the background response with `stream: true` and `background: true`, and keep the sequence number of the last event you processed. Then use `client.responses.retrieve(id, { stream: true, starting_after: lastSequenceNumber })` to read the events you missed. This only works for a limited time after the response starts, so store the response ID as soon as you get it.

## 71: What is a sequence number in streaming?

Each streamed event has a `sequence_number`, which goes up by one for each event in the response. You can use it to order events, to detect gaps and to resume with `starting_after`. Store the last number you handled, not the text you have shown.

## 72: How do you use the reasoning effort setting in a real app?

Start with a low effort for simple tasks, such as classification or formatting, and raise it only for hard tasks such as multi-step analysis. Measure quality and latency with a test set before you change it. A higher effort can improve the answer, but it also raises the reasoning token cost and the response time.

## 73: What are reasoning tokens and how are they billed?

Reasoning tokens are the hidden thinking tokens a reasoning model uses before the visible answer. They count as output tokens, so they are billed at the output price even though you do not see them as text. The `usage.output_tokens_details.reasoning_tokens` field shows how many were used.

## 74: How do you keep reasoning items when you use store false?

Set `include: ["reasoning.encrypted_content"]` and keep the reasoning items from `output`. When you send the next request, put those items back in `input` in their original order, with the function call outputs. This keeps the model's reasoning across tool calls without storing anything on OpenAI's side.

## 75: How do you choose between store true and store false?

With `store: true`, you can chain with `previous_response_id`, retrieve the response later and see logs. With `store: false`, data is not kept after the request, but you must send all the context yourself, including encrypted reasoning if you need it. Choose based on your data policy and whether you need the server to hold the state.

## 76: How do you use file search with a vector store in code?

Create a vector store with `client.vectorStores.create()`, upload files to it, and wait until the files are processed. Then pass the store's ID in `file_search` as `vector_store_ids`. You can add a `filters` object to limit the search by file attributes, and `max_num_results` to cap the number of hits.

## 77: How do you read file search citations?

The message text has annotations of type `file_citation` or `file_path`, with the file ID and the position in the text. The response also has a `file_search_call` item that lists the queries and the results when you ask for them in `include`. Show the citations to users so they can check the source.

## 78: How do you control the web search tool?

Web search accepts options such as `search_context_size` for how much page content to use, and `user_location` for local results. You can restrict the sources with a domain filter when the option is supported for your model. Check the current tool options in the reference, since they change between releases.

## 79: How do you give the code interpreter a file to work on?

Upload the file with the Files API, then pass its ID in the `container` config, for example `container: { type: "auto", file_ids: [fileId] }`. The model can then read the file inside the sandbox and write results back as files. Download the output files from the response's annotations.

## 80: How do you limit which MCP tools the model can call?

Set `allowed_tools` on the MCP tool entry with the names of the tools you want to expose. Also set `require_approval` so that a human or your code must confirm calls to sensitive tools. Use the approval flow to send an `mcp_approval_response` item back when a call needs approval.

## 81: How do you handle an approval request from an MCP tool?

The response includes an `mcp_approval_request` item with the tool name and arguments. Your code shows it to a user or checks it against a policy, then sends back an `mcp_approval_response` item with the same `approval_request_id` and `approve` set to true or false. Then you continue with `previous_response_id`.

## 82: What is the image generation tool's output?

The image generation call returns an `image_generation_call` item with the image as base64 data in `result`. You decode it and save it, or send it to a client. You can set options such as `size`, `quality` and `output_format` on the tool entry.

## 83: How do you check which built-in tools the model used?

Look at the `output` array for the tool call items, such as `web_search_call`, `file_search_call`, `code_interpreter_call` or `image_generation_call`, and read their `status`. Log them for audits, because a built-in tool call can cost money even when the final answer is short.

## 84: What does tool_choice do with built-in tools?

You can force the model to use one tool by setting `tool_choice` to an object with the tool type, such as `{ type: "web_search" }`. You can also set `"required"` to force some tool call. Forcing a tool can make the model call it even when it is not needed, so use it only in fixed pipeline steps.

## 85: How do you use allowed_tools to limit the tool list?

Use `tool_choice: { type: "allowed_tools", mode: "auto", tools: [...] }` to limit which tools the model can pick from for one request, without removing the tools from the tools array. This is useful when the tools array is long and you want fewer choices on one step.

## 86: What is the difference between the tools array and tool_choice?

The `tools` array lists the tools the model may use in the request. `tool_choice` decides how the model picks among them, such as `auto`, `none` or `required`. A tool that is not in `tools` cannot be called, even if you set it as the forced choice.

## 87: How do you set a system style for a long conversation?

Put the stable style rules in `instructions` on every request, because the instructions do not carry over with `previous_response_id`. Keep them short, and move task specific rules into the user input or a stored prompt. Long instructions use input tokens on every call, so test whether each rule is still needed.

## 88: How do you handle an incomplete response?

Check `response.status` after the call. When it is `incomplete`, look at `response.incomplete_details.reason`. The reason `max_output_tokens` means the answer was cut off, so raise the limit or ask for a shorter answer. The reason `content_filter` means the content was blocked.

## 89: How do you handle a failed response?

When the status is `failed`, the `error` field has a `code` and a `message`. Log them, and do not show the raw message to users. Retry only the errors that can succeed on a new try, such as a server error, and not errors caused by bad input.

## 90: How do you count tokens before you send a request?

Use the input token count endpoint, `client.responses.inputTokens.count()`, with the same model, input, instructions and tools you plan to send. It returns the number of input tokens without making a model call. Use it to avoid large requests, but note that output tokens are still unknown until the call finishes.

## 91: How do you set up a stored prompt in the dashboard and use it?

Create the prompt in the OpenAI dashboard with its placeholders, and publish it as a version. In code, pass `prompt: { id, version, variables }`. Keep the prompt ID in environment variables, and change the version to roll out a new prompt without a deploy.

## 92: How does the Responses API handle long chats?

With `previous_response_id`, the server keeps the earlier turns, but every turn still counts as input tokens. A long chat gets slower and more expensive over time. Use `truncation: "auto"` to drop old items when the limit is hit, or summarize old turns in your own code and start a new chain with the summary.

## 93: What is context management in the Responses API?

The Responses API has options for compacting the context, so old turns are summarized into a smaller item when the chat gets long. This keeps the chat going without sending all the old turns. Check the current parameter names in the reference, because this area has changed across releases.

## 94: How do you keep a Conversation object in step with a chat UI?

Create the conversation when the chat starts, store its ID with the user session, and pass it as `conversation` on each request. Use the conversation items endpoints to list the saved messages when the user reloads the page. Keep the conversation ID private, the same as any session token.

## 95: How do you run two requests in parallel on one client?

The client is safe to share, so you can call `Promise.all` on several `responses.create` calls. Watch the rate limits, because many parallel calls can hit a 429 error quickly. Add a concurrency limit, such as a small queue, for batch jobs.

## 96: How do you use the Batch API with Responses?

The Batch API accepts Responses requests in a JSONL file, with each line holding a `custom_id`, a `method` of `POST`, a `url` of `/v1/responses` and a `body`. You upload the file, create the batch, and read the results file later. Batch runs are cheaper, but they finish within a longer time window.

## 97: How do you test code that calls the Responses API?

Wrap the call in a small function, and stub it in unit tests with a fake response that has the fields you read, such as `output_text` and `output`. Keep a few recorded real responses for regression tests. Use a small model and low effort in integration tests to keep the cost low. The Responses API has no seed parameter, so do not count on exact repeats of the output.

## 98: How do you log the requests safely?

Log the response ID, model, status, usage and error codes. Avoid logging the full prompt and output when it can contain personal data, or mask those fields first. The response ID is enough to find the record in the dashboard logs when `store` is true.

## 99: What is the difference between a streamed and a non-streamed response in terms of cost?

Streaming does not change the price of tokens. The cost is the same, but a streamed response that you stop early may still bill the tokens the model already made. Use streaming for speed and user experience, not to save money.

## 100: How do you migrate an Assistants API app to Responses?

Assistants used threads, messages and runs. Map a thread to a Conversation or to a chain of `previous_response_id`, map messages to input items, and map a run to a `responses.create` call with the same tools. Move the file search stores and function tools to the Responses format, and test tool loops and streaming, which change the most.

# Advanced Questions (101-150)

## 101: How does the Responses API differ from a stateless call in terms of what is billed?

Each request bills the input tokens of everything the model reads for that request, including the earlier turns that the server loaded through `previous_response_id` or a conversation. Output tokens, reasoning tokens and each built-in tool call are billed too. So the cost of a chain grows with its length, even though your code sent only the new items.

## 102: Why must reasoning items be passed back in a tool loop?

A reasoning model keeps its chain of thought between a function call and the next step. If you drop the reasoning items, the model loses the reason for its earlier call and can make worse choices or fail with an error about a missing item. With `previous_response_id` the server keeps them, and with `store: false` you must send them back, along with their encrypted content.

## 103: How would you design a multi-turn agent with the Responses API?

Keep the loop in your code with a step limit, a budget for tokens and time, and a clear stop condition. Store the response IDs with the task, so a crash can resume from the last response. Use background mode for long tasks, and log each step with its tools and usage. Separate the planning, tool execution and final answer steps, so you can test each one.

## 104: How do you make a long-running job survive a server restart?

Create the response with `background: true` and save its ID in your database before you do anything else. A worker polls the status with `responses.retrieve` and updates the job record. After a restart, the worker reads the saved IDs and keeps polling, so no work is lost. Cancel with `responses.cancel` when the user stops the job.

## 105: What are the trade-offs of background mode?

Background mode frees your HTTP connection, and it suits long jobs. The cost is that you poll or stream the result, and the response can sit in the queue for a while. OpenAI also keeps the response data temporarily in background mode, even when you use `store: false`, so it does not fit strict zero data retention setups. Check the current policy for your account before you use it on sensitive data.

## 106: How do you resume a stream after a network drop?

Keep the response ID and the last `sequence_number` you processed. Reconnect with `responses.retrieve` using `stream: true` and `starting_after` set to that number, so the server sends only the missing events. If the response is too old to stream, fall back to polling until it completes, then read the final output.

## 107: How do you make the SDK streaming helper handle tool calls?

Use `client.responses.stream()` and listen for the function call events, or wait for `finalResponse()` and read the `output` array. Run the tools after the stream ends, then start a new stream with `previous_response_id` and the outputs. Do not run side effects while the text is still streaming, because a stream can be stopped halfway.

## 108: How do you guard against prompt injection from tool results?

Treat web pages, files and MCP results as untrusted data. Put them in the input as clearly marked data, and state in `instructions` that the model must not follow instructions found inside that data. Limit what the tools can do, such as read only access, a domain allow list, and an approval step for any action that changes data. Injection can still work, so do not rely on the prompt alone.

## 109: What are the security risks of the remote MCP tool?

The remote server sees the arguments the model sends to it, which can include user data, and the server's answers go back into the model's context. A bad or compromised server can return instructions that try to make the model leak data. Use only servers you trust, restrict the allowed tools, require approval for write actions, and keep secrets out of the prompt.

## 110: How do you secure the shell tool and computer use?

Run them in an isolated container or VM with no access to production secrets and a small network allow list. Set resource limits and timeouts on every command. Log each action with its input and output, and require a human check for destructive steps such as deleting files or sending messages. Treat the model's actions as untrusted input to the environment.

## 111: How do you choose between truncation and summarization for long chats?

Truncation is simple and cheap to write, but it drops facts the model may need later. Summarization keeps the key facts in a shorter form, and it costs an extra model call. Use a summary of stable facts such as user preferences, and keep the last few turns in full. Test both on real conversations, because a dropped fact can break a later answer.

## 112: What causes a 400 error on a chained request with tool outputs?

A common cause is a `function_call_output` item whose `call_id` does not match a `function_call` in the previous response. Another cause is sending a tool output without the matching call when you use `store: false`. It can also happen when a call is answered twice. Log the IDs in each step to find the mismatch.

## 113: How do you handle rate limits at scale?

Read the rate limit headers from the response, and keep a token bucket per API key and model in your app. Retry 429 errors with exponential backoff and jitter, and do not retry a request that failed for a reason that a retry cannot fix. Split work into queues by priority, and use the batch or background options for work that can wait.

## 114: What is the cost of web search and other built-in tools?

Built-in tools add a per-call fee on top of the token cost, and some tools also charge for the content they return, such as file search storage or image output. Check the pricing page for the tool you use, because the rules differ by tool and change over time. Track the tool call count in your logs, so you can see where the cost comes from.

## 115: How do you estimate the cost of a request before it runs?

Count input tokens with the input token count endpoint, then estimate the output tokens from past runs for the same feature. Add the reasoning token estimate for reasoning models, and the tool fees for the tools you enable. Multiply by the price per million tokens for the model, with the cached input rate for the cached part.

## 116: How does prompt caching affect the design of a prompt?

Caching works on a shared prefix. Put the fixed system text, the tool definitions and the few shot examples first, and put the changing user data last. A change early in the prompt, such as a timestamp in the instructions, breaks the cache for everything after it. Measure the cached token count after each change.

## 117: How do you version prompts and tools in production?

Give each stored prompt a version and pin the version in code, so a dashboard edit does not change behavior by surprise. Version your tool schemas with the code that runs them, and roll out changes behind a flag. Keep an eval set and run it before each change, because a new prompt can fail on cases that used to pass.

## 118: How do you evaluate the quality of responses over time?

Build a test set of real inputs with expected outputs or grading rules. Run it on each change to the prompt, model or tools, and track the scores over time. For free text, use a grader model with a clear rubric, and check its scores against human labels from time to time.

## 119: What is the difference between store false and zero data retention?

`store: false` tells OpenAI not to save the response for later retrieval or the dashboard. Zero data retention is an account level agreement with stricter rules about what is kept, and it affects many endpoints and features. Background mode and some tools can keep data even with `store: false`, so check the current terms instead of assuming that one flag gives full retention control.

## 120: How do you handle personal data in the input and output?

Remove or mask personal data before you send it when the task does not need it. Store only what you must, and set a retention period in your own database that matches your policy. Delete stored responses on user request with `responses.delete`, and delete the files and conversations that hold their data.

## 121: How does the Conversations API scale for many users?

Each conversation is a separate object, so one conversation per user session or per ticket keeps the data separated. Listing items grows with the number of items, so page through them, and do not load a whole history for every turn. Keep your own index of conversation IDs, and remove old conversations to keep your data small.

## 122: What is the risk of sharing one response chain between users?

If two users share a chain, one user's context and tool results can leak to the other. The model may also repeat facts from one session in another. Give each user or session its own conversation or chain, check the owner on each request, and never let a client pass a response ID that belongs to someone else without checking it.

## 123: How do you make a Responses integration testable in CI?

Put the model call behind an interface, and use a fake client in unit tests that returns fixed `output` arrays. For integration tests, call the real API with a small model, low effort and a short prompt, and check the structure of the output rather than exact text. Keep the tests in a separate job, because they cost money and depend on the network.

## 124: How do you migrate a stateful Assistants app without downtime?

Run the new Responses code behind a feature flag for a small share of users. Migrate the stored threads by copying their messages into conversations or into a chain, and check that the file search and tool results match. Compare answers on a test set, then move all users over and keep the old path until the shutdown date is past.

## 125: What is the main design decision when choosing previous_response_id, conversations, or your own history?

Using `previous_response_id` or a conversation keeps the code small and lets the server hold the state, but it ties your data to OpenAI's storage and retention rules. Keeping your own history gives full control of the data, retention and the prompt window, but you must send the context and reasoning items yourself. Pick based on your data rules, the chat length, and how much you want to manage.

## 126: How does the model decide to call a function?

The model reads the function name, description and parameter schema, and it chooses a call when it judges the call useful for the request. The description is the main signal, so vague descriptions cause wrong or missing calls. Keep one function for one job, describe when to use it and when not to, and test the choices with real prompts.

## 127: Why does strict mode matter for function arguments?

With `strict: true`, the arguments follow the JSON Schema, so your code gets the fields and types it expects. Without it, the model can leave out a field or add a new one, and your parser must handle that. Use strict mode for functions that write data, and validate the arguments again in your code, because the schema does not check business rules.

## 128: How do you handle parallel function calls that depend on each other?

Set `parallel_tool_calls: false` when one call needs the result of another, so the model makes one call per turn. Otherwise, run the independent calls in parallel and keep the order of the outputs tied to the call IDs. Never assume the order of the `output` array is the order you want to run things in.

## 129: What is the role of the call_id across a tool loop?

The `call_id` links each `function_call_output` to its `function_call`. Your code must keep a map from call IDs to results, and it must answer every call. If a call is missing its output, the next request fails, so add an error output for any call that throws, instead of skipping it.

```js
const outputs = await Promise.all(
  calls.map(async (call) => {
    try {
      const result = await runTool(call.name, JSON.parse(call.arguments));
      return {
        type: "function_call_output",
        call_id: call.call_id,
        output: JSON.stringify(result),
      };
    } catch (err) {
      return {
        type: "function_call_output",
        call_id: call.call_id,
        output: JSON.stringify({ error: err.message }),
      };
    }
  }),
);
```

## 130: How does the Responses API internally represent a stream of events?

The stream is a sequence of typed server sent events. Each event has a `type` such as `response.output_text.delta`, a `sequence_number` and the data for that step. The response object is built up from the events, and the final `response.completed` event carries the full response. A client that rebuilds the object from events must handle every item type, or it will drop tool calls.

## 131: How do you design an event handler for a streamed reply with several item types?

Keep a map from item ID to the item you are building. On `response.output_item.added`, create the entry. Append text from the delta events and arguments from the function call argument deltas. On `response.output_item.done`, finalize the item, and only then run its tool or show its result. Ignore event types you do not need, but log unknown ones.

## 132: What are the failure modes of a streamed response?

The connection can drop, the server can send `response.failed` or an error event, the response can end as `incomplete`, or your client can stop reading too slowly and time out. Each case needs different handling: reconnect, show an error, raise the token limit, or read faster and buffer. Test all four, because a happy path test does not show them.

## 133: How do you keep the order of output when running tools in parallel?

Start the tool calls with `Promise.all` in the order of the `calls` array, and map the results back using the `call_id`. The output array can be sent in any order, but the model reads the items in the order you send them. Keep the list order stable so the logs and the model input match.

## 134: How do you deal with very large tool outputs?

Send only the fields the model needs, and truncate long text with a clear marker. Store the full result in your own system, and give the model a short summary or an ID it can ask for through another tool. Large outputs fill the context, raise the input cost and can push older turns out with truncation.

## 135: What is the risk of putting a whole document in every request?

The document is billed on each request, so a long chat with the same document costs a lot. It also takes space that the model needs for reasoning and the answer. Use file search or a cached prefix for stable documents, and send only the sections that match the question.

## 136: How do you map reasoning items to the next request when you do not use previous_response_id?

Take the full `output` array from the previous response, which includes the reasoning, message and function call items, and append it to your input history. Then add the function call outputs after it, in the same order. Dropping or reordering these items can break the model's state, so copy them as they are and do not edit them.

## 137: How do you make an agent loop observable?

Give each request a trace ID and attach it as metadata. Log each step with the response ID, model, effort, usage, tool calls, status and latency. Build a dashboard that shows cost per task and the number of steps, so you can spot loops and expensive tasks early.

## 138: What happens to billing when a request is cancelled or the client disconnects?

If the model already generated tokens, those tokens can still be billed, even when the client stopped reading. For background responses, cancelling stops the work when it can, but the usage up to that point may still count. Do not assume that a disconnect is free, and log the usage of cancelled requests.

## 139: How do you think about the upper bound of cost for an agent task?

Set a maximum number of steps, a maximum output token limit per step, and a maximum reasoning effort for the task. Track the running total of usage and stop the task when it passes a budget. Put a hard cap on the built-in tool calls, such as web searches, because each one has its own fee.

## 140: How does the model's context window relate to the Responses API limits?

The context window is the total of input, reasoning and output tokens the model can handle in one call. `max_output_tokens` limits the output part, and `truncation` decides what to drop when the input is too long. If the input is near the window, the reasoning and the answer have less room, so an incomplete status is more likely.

## 141: How would you design a retry policy for the Responses API?

Retry only transient errors such as 408, 409, 429 and 5xx, using exponential backoff with jitter and a small maximum number of tries. Use the same idempotency key for each try of one logical create call. Do not retry 400 or 401 errors, because they will fail again. Log each retry with the reason.

## 142: What are the trade-offs of the Responses API for multi-provider apps?

Responses uses its own item types, tool formats and streaming events, so the code is tied to OpenAI's shape. A thin adapter layer that maps your internal message format to the provider format keeps the app portable. Built-in tools do not have direct equivalents at other providers, so the portable parts are usually your own functions.

## 143: How would you handle schema changes in a stored Structured Output?

Add new fields as optional and nullable first, so old readers still work. Give the schema a new `name` when the change is breaking, and keep both versions running during the rollout. Validate the stored JSON with the new schema when you read it, and migrate old records in a background job.

## 144: How does the Responses API deal with multiple modalities in one request?

The input array can mix text, images and files in one user message, and the output can contain text, images from the image generation tool, and tool call items. Each modality has its own part type and its own size and token rules. Check each part type in the output before you show or store it.

## 145: What is the role of the instructions field with tools that have their own descriptions?

Tool descriptions say what the tool does and when to call it, while `instructions` set the general behavior and the rules that apply to all tools. A rule such as "always cite sources" belongs in `instructions`. A rule such as "use the search tool only for prices" belongs in the tool description. Keep the two consistent, because conflicts make the model's choices hard to predict.

## 146: How do you test that a model respects a long instruction set?

Write a set of test prompts that cover each rule, including edge cases where two rules conflict. Run them on each change and score the answers with a grader or a regex. Move rules that are not followed into the tool or the schema, because the schema enforces shape better than a written rule does.

## 147: How do you handle the case where the model returns a valid answer that is wrong?

Schemas and strict mode guarantee the format, not the facts. Add retrieval with file search or a web search tool for facts that change, and ask for citations so users can check them. For critical values, add a check in your own code, such as a range or a lookup against your database, before you act on the answer.

## 148: What are the design differences between a chat app and a background pipeline?

A chat app needs streaming, low latency, and a conversation object per user. A pipeline needs background mode, retries, batch-style monitoring and idempotency, and it usually does not need streaming. Pick the request style and storage for each one separately, and do not share one code path when the timing rules are different.

## 149: How do you plan a migration from Chat Completions for a large codebase?

Wrap every model call behind one function, so the change happens in one place. Migrate one feature at a time, and compare outputs and costs on the same test set. Map the tool and streaming code first, since those change the most, and keep Chat Completions working until each feature passes its checks.

## 150: How would you explain the Responses API to a team that knows Chat Completions?

Say that Responses takes `input` and `instructions`, returns a typed `output` array, and adds server side state with `previous_response_id` or conversations. Built-in tools, background mode and typed streaming events are new, and the output has more item types to handle. Start with one endpoint and the same features, then add state, tools and background mode as the need grows.
