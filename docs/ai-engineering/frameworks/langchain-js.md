# LangChain.js Interview Questions and Answers

_Last updated: December 9, 2026_

50 interview questions with answers about LangChain.js, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target LangChain.js 1.x (the `langchain` package 1.5 line with `@langchain/core` 1.x, running on Node.js 22 or newer), with LangGraph.js and LangSmith where they come up. All code is TypeScript or JavaScript.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is LangChain.js?](#1-what-is-langchainjs)
- [2: Which npm packages make up the LangChain.js ecosystem?](#2-which-npm-packages-make-up-the-langchainjs-ecosystem)
- [3: How do you install LangChain.js for OpenAI?](#3-how-do-you-install-langchainjs-for-openai)
- [4: Which Node.js version does LangChain.js 1.x need?](#4-which-nodejs-version-does-langchainjs-1x-need)
- [5: Why do the provider packages sit outside the main langchain package?](#5-why-do-the-provider-packages-sit-outside-the-main-langchain-package)
- [6: What is the difference between langchain and @langchain/langgraph?](#6-what-is-the-difference-between-langchain-and-langchainlanggraph)
- [7: How do you create a chat model with initChatModel?](#7-how-do-you-create-a-chat-model-with-initchatmodel)
- [8: How do you create a chat model with a provider class?](#8-how-do-you-create-a-chat-model-with-a-provider-class)
- [9: What does model.invoke return?](#9-what-does-modelinvoke-return)
- [10: What message classes does LangChain.js provide?](#10-what-message-classes-does-langchainjs-provide)
- [11: Can you pass plain objects instead of message classes?](#11-can-you-pass-plain-objects-instead-of-message-classes)
- [12: What is a Runnable?](#12-what-is-a-runnable)
- [13: How do you stream a response from a chat model?](#13-how-do-you-stream-a-response-from-a-chat-model)
- [14: What does batch do?](#14-what-does-batch-do)
- [15: What does LCEL mean in LangChain.js?](#15-what-does-lcel-mean-in-langchainjs)
- [16: How do you build a simple chain with a prompt, a model and a parser?](#16-how-do-you-build-a-simple-chain-with-a-prompt-a-model-and-a-parser)
- [17: What does StringOutputParser do?](#17-what-does-stringoutputparser-do)
- [18: What is a prompt template in LangChain.js?](#18-what-is-a-prompt-template-in-langchainjs)
- [19: What is MessagesPlaceholder used for?](#19-what-is-messagesplaceholder-used-for)
- [20: What is a tool in LangChain.js?](#20-what-is-a-tool-in-langchainjs)
- [21: How do you define a tool with the tool helper?](#21-how-do-you-define-a-tool-with-the-tool-helper)
- [22: Why does the tool description matter?](#22-why-does-the-tool-description-matter)
- [23: How do you attach tools to a chat model?](#23-how-do-you-attach-tools-to-a-chat-model)
- [24: What is the tool_calls field on an AIMessage?](#24-what-is-the-tool_calls-field-on-an-aimessage)
- [25: What is a ToolMessage?](#25-what-is-a-toolmessage)
- [26: What does createAgent return?](#26-what-does-createagent-return)
- [27: How do you create a basic agent with createAgent?](#27-how-do-you-create-a-basic-agent-with-createagent)
- [28: How do you call an agent?](#28-how-do-you-call-an-agent)
- [29: Where is the final answer in an agent result?](#29-where-is-the-final-answer-in-an-agent-result)
- [30: What does the systemPrompt option do in createAgent?](#30-what-does-the-systemprompt-option-do-in-createagent)
- [31: What are the main stream modes for agents?](#31-what-are-the-main-stream-modes-for-agents)
- [32: Why does an agent need a checkpointer?](#32-why-does-an-agent-need-a-checkpointer)
- [33: How do you keep a conversation going across several calls?](#33-how-do-you-keep-a-conversation-going-across-several-calls)
- [34: What is a thread_id?](#34-what-is-a-thread_id)
- [35: How do you get structured output from createAgent?](#35-how-do-you-get-structured-output-from-createagent)
- [36: What does withStructuredOutput do?](#36-what-does-withstructuredoutput-do)
- [37: Why use Zod for structured output and tool schemas?](#37-why-use-zod-for-structured-output-and-tool-schemas)
- [38: How do you get a TypeScript type from a Zod schema?](#38-how-do-you-get-a-typescript-type-from-a-zod-schema)
- [39: What is a Document in LangChain.js?](#39-what-is-a-document-in-langchainjs)
- [40: What are document loaders?](#40-what-are-document-loaders)
- [41: What is RecursiveCharacterTextSplitter?](#41-what-is-recursivecharactertextsplitter)
- [42: What do chunkSize and chunkOverlap mean?](#42-what-do-chunksize-and-chunkoverlap-mean)
- [43: What is an embedding model?](#43-what-is-an-embedding-model)
- [44: What is a vector store?](#44-what-is-a-vector-store)
- [45: What is a retriever?](#45-what-is-a-retriever)
- [46: How does LangSmith tracing get turned on?](#46-how-does-langsmith-tracing-get-turned-on)
- [47: How do you handle a failed model call?](#47-how-do-you-handle-a-failed-model-call)
- [48: How do you pass tags and metadata to a run?](#48-how-do-you-pass-tags-and-metadata-to-a-run)
- [49: What are callbacks in LangChain.js?](#49-what-are-callbacks-in-langchainjs)
- [50: How do you load environment variables in a Node.js LangChain.js app?](#50-how-do-you-load-environment-variables-in-a-nodejs-langchainjs-app)

### Moderate Questions (51-100)

- [51: How do you add middleware to an agent?](#51-how-do-you-add-middleware-to-an-agent)
- [52: How do you write custom middleware in LangChain.js?](#52-how-do-you-write-custom-middleware-in-langchainjs)
- [53: What is the difference between beforeModel and wrapModelCall?](#53-what-is-the-difference-between-beforemodel-and-wrapmodelcall)
- [54: Which built-in middleware does LangChain.js provide?](#54-which-built-in-middleware-does-langchainjs-provide)
- [55: How does human-in-the-loop approval work in an agent?](#55-how-does-human-in-the-loop-approval-work-in-an-agent)
- [56: How do you resume a paused agent run?](#56-how-do-you-resume-a-paused-agent-run)
- [57: How does a tool get runtime data such as a user ID without the model seeing it?](#57-how-does-a-tool-get-runtime-data-such-as-a-user-id-without-the-model-seeing-it)
- [58: How do you return both text and a richer result from a tool?](#58-how-do-you-return-both-text-and-a-richer-result-from-a-tool)
- [59: How should a tool report an error?](#59-how-should-a-tool-report-an-error)
- [60: How do you limit how many tool calls an agent can make?](#60-how-do-you-limit-how-many-tool-calls-an-agent-can-make)
- [61: Why would you summarize message history in an agent?](#61-why-would-you-summarize-message-history-in-an-agent)
- [62: How do you switch model providers without rewriting the app?](#62-how-do-you-switch-model-providers-without-rewriting-the-app)
- [63: How do you add a fallback model?](#63-how-do-you-add-a-fallback-model)
- [64: What does withRetry do, and how is it different from maxRetries?](#64-what-does-withretry-do-and-how-is-it-different-from-maxretries)
- [65: What does bind do on a model?](#65-what-does-bind-do-on-a-model)
- [66: How do you read token usage from a model response?](#66-how-do-you-read-token-usage-from-a-model-response)
- [67: How do you stream agent output to an HTTP client?](#67-how-do-you-stream-agent-output-to-an-http-client)
- [68: Why must API keys stay on the server, even in a browser app?](#68-why-must-api-keys-stay-on-the-server-even-in-a-browser-app)
- [69: What limits apply when running LangChain.js on an edge runtime?](#69-what-limits-apply-when-running-langchainjs-on-an-edge-runtime)
- [70: How do you test a chain without calling a real model?](#70-how-do-you-test-a-chain-without-calling-a-real-model)
- [71: When should you use a chain instead of an agent?](#71-when-should-you-use-a-chain-instead-of-an-agent)
- [72: How do you run your own code inside a chain?](#72-how-do-you-run-your-own-code-inside-a-chain)
- [73: What happens when you put a plain object in the middle of a pipe?](#73-what-happens-when-you-put-a-plain-object-in-the-middle-of-a-pipe)
- [74: What does RunnablePassthrough.assign do?](#74-what-does-runnablepassthroughassign-do)
- [75: How do you cancel a running model call or agent run?](#75-how-do-you-cancel-a-running-model-call-or-agent-run)
- [76: When would you use JsonOutputParser instead of withStructuredOutput?](#76-when-would-you-use-jsonoutputparser-instead-of-withstructuredoutput)
- [77: What are the steps of a RAG indexing pipeline in LangChain.js?](#77-what-are-the-steps-of-a-rag-indexing-pipeline-in-langchainjs)
- [78: How do you build the query side of a RAG chain?](#78-how-do-you-build-the-query-side-of-a-rag-chain)
- [79: What goes wrong when two copies of @langchain/core are installed?](#79-what-goes-wrong-when-two-copies-of-langchaincore-are-installed)
- [80: How do you use tools that come from an MCP server?](#80-how-do-you-use-tools-that-come-from-an-mcp-server)
- [81: How do you send an image to a chat model?](#81-how-do-you-send-an-image-to-a-chat-model)
- [82: How do you run a local model with LangChain.js?](#82-how-do-you-run-a-local-model-with-langchainjs)
- [83: How do you limit concurrency for batch calls?](#83-how-do-you-limit-concurrency-for-batch-calls)
- [84: How do you test an agent's behavior over many examples?](#84-how-do-you-test-an-agents-behavior-over-many-examples)
- [85: What changed when moving from createReactAgent to createAgent in JavaScript?](#85-what-changed-when-moving-from-createreactagent-to-createagent-in-javascript)
- [86: What replaced AgentExecutor in LangChain.js?](#86-what-replaced-agentexecutor-in-langchainjs)
- [87: What replaced the message history wrappers for chains?](#87-what-replaced-the-message-history-wrappers-for-chains)
- [88: How do you see each step of a chain as it runs?](#88-how-do-you-see-each-step-of-a-chain-as-it-runs)
- [89: How do you handle content that is a string or an array in AIMessage?](#89-how-do-you-handle-content-that-is-a-string-or-an-array-in-aimessage)
- [90: How do you keep the bundle small for a browser or edge build?](#90-how-do-you-keep-the-bundle-small-for-a-browser-or-edge-build)
- [91: What causes "require() of ES Module" errors with LangChain.js?](#91-what-causes-require-of-es-module-errors-with-langchainjs)
- [92: How do you handle rate limit errors from a provider?](#92-how-do-you-handle-rate-limit-errors-from-a-provider)
- [93: What does recursionLimit protect against?](#93-what-does-recursionlimit-protect-against)
- [94: What should you do when structured output fails validation?](#94-what-should-you-do-when-structured-output-fails-validation)
- [95: Why do tools with side effects need extra care?](#95-why-do-tools-with-side-effects-need-extra-care)
- [96: How do you guard an agent against prompt injection from tool output?](#96-how-do-you-guard-an-agent-against-prompt-injection-from-tool-output)
- [97: Should you use LangChain.js or call the provider SDK directly?](#97-should-you-use-langchainjs-or-call-the-provider-sdk-directly)
- [98: How do you use LangChain.js with Express or Fastify?](#98-how-do-you-use-langchainjs-with-express-or-fastify)
- [99: How do you use LangChain.js in a Next.js app?](#99-how-do-you-use-langchainjs-in-a-nextjs-app)
- [100: What version rules should you follow when upgrading LangChain.js?](#100-what-version-rules-should-you-follow-when-upgrading-langchainjs)

### Advanced Questions (101-150)

- [101: How is the agent loop built inside createAgent?](#101-how-is-the-agent-loop-built-inside-createagent)
- [102: How is the message list merged in agent state?](#102-how-is-the-message-list-merged-in-agent-state)
- [103: How does LangGraph.js define state for a custom graph?](#103-how-does-langgraphjs-define-state-for-a-custom-graph)
- [104: How does config reach nested calls without being passed by hand in Node?](#104-how-does-config-reach-nested-calls-without-being-passed-by-hand-in-node)
- [105: What happens when a model returns several tool calls in one turn?](#105-what-happens-when-a-model-returns-several-tool-calls-in-one-turn)
- [106: What is the difference between MemorySaver and a database checkpointer?](#106-what-is-the-difference-between-memorysaver-and-a-database-checkpointer)
- [107: Why must tools with side effects be idempotent when runs can resume?](#107-why-must-tools-with-side-effects-be-idempotent-when-runs-can-resume)
- [108: How does streaming work from the model to the client in Node?](#108-how-does-streaming-work-from-the-model-to-the-client-in-node)
- [109: Can you stream several kinds of updates at once?](#109-can-you-stream-several-kinds-of-updates-at-once)
- [110: How does an abort signal reach the provider and the tools?](#110-how-does-an-abort-signal-reach-the-provider-and-the-tools)
- [111: What problems come from mixing Zod versions in a project?](#111-what-problems-come-from-mixing-zod-versions-in-a-project)
- [112: How does createAgent choose between ProviderStrategy and ToolStrategy for structured output?](#112-how-does-createagent-choose-between-providerstrategy-and-toolstrategy-for-structured-output)
- [113: What are model profiles and why does LangChain.js need them?](#113-what-are-model-profiles-and-why-does-langchainjs-need-them)
- [114: Why do optional and nullable Zod fields cause problems with some providers?](#114-why-do-optional-and-nullable-zod-fields-cause-problems-with-some-providers)
- [115: In what order do middleware hooks run when several are listed?](#115-in-what-order-do-middleware-hooks-run-when-several-are-listed)
- [116: How do you expose different tools to different users with middleware?](#116-how-do-you-expose-different-tools-to-different-users-with-middleware)
- [117: How does long-term memory differ from a checkpointer?](#117-how-does-long-term-memory-differ-from-a-checkpointer)
- [118: When should one agent call another agent as a tool?](#118-when-should-one-agent-call-another-agent-as-a-tool)
- [119: How do you route work between agents with LangGraph.js?](#119-how-do-you-route-work-between-agents-with-langgraphjs)
- [120: How does a node pause for a human with interrupt?](#120-how-does-a-node-pause-for-a-human-with-interrupt)
- [121: Why can code before interrupt run twice?](#121-why-can-code-before-interrupt-run-twice)
- [122: How do subgraphs keep their state separate?](#122-how-do-subgraphs-keep-their-state-separate)
- [123: What affects time to first token in a LangChain.js agent?](#123-what-affects-time-to-first-token-in-a-langchainjs-agent)
- [124: What can slowly leak memory in a long-running Node.js server?](#124-what-can-slowly-leak-memory-in-a-long-running-nodejs-server)
- [125: Why can tokenization block the event loop?](#125-why-can-tokenization-block-the-event-loop)
- [126: How do you index documents incrementally without re-embedding everything?](#126-how-do-you-index-documents-incrementally-without-re-embedding-everything)
- [127: How do you tune chunk size for retrieval quality?](#127-how-do-you-tune-chunk-size-for-retrieval-quality)
- [128: What does a reranker add to a RAG pipeline?](#128-what-does-a-reranker-add-to-a-rag-pipeline)
- [129: How do you check that a RAG answer is grounded in the retrieved text?](#129-how-do-you-check-that-a-rag-answer-is-grounded-in-the-retrieved-text)
- [130: What security risk do URL-based document loaders carry?](#130-what-security-risk-do-url-based-document-loaders-carry)
- [131: What should you keep out of LangSmith traces?](#131-what-should-you-keep-out-of-langsmith-traces)
- [132: How do you stop a tool from being used for SQL injection?](#132-how-do-you-stop-a-tool-from-being-used-for-sql-injection)
- [133: How do you add OpenTelemetry to a LangChain.js app?](#133-how-do-you-add-opentelemetry-to-a-langchainjs-app)
- [134: How do you test agent code when model output changes between runs?](#134-how-do-you-test-agent-code-when-model-output-changes-between-runs)
- [135: How do you reduce cold start time for a serverless LangChain.js function?](#135-how-do-you-reduce-cold-start-time-for-a-serverless-langchainjs-function)
- [136: How do you run LangChain.js agents across several server instances?](#136-how-do-you-run-langchainjs-agents-across-several-server-instances)
- [137: What are the main levers for controlling cost in an agent?](#137-what-are-the-main-levers-for-controlling-cost-in-an-agent)
- [138: How do you separate provider errors, tool errors and validation errors?](#138-how-do-you-separate-provider-errors-tool-errors-and-validation-errors)
- [139: How would you design a support agent that can issue refunds?](#139-how-would-you-design-a-support-agent-that-can-issue-refunds)
- [140: How do you debug an agent that is slow in production?](#140-how-do-you-debug-an-agent-that-is-slow-in-production)
- [141: How can a tool send progress to the UI before it finishes?](#141-how-can-a-tool-send-progress-to-the-ui-before-it-finishes)
- [142: What differs when porting a Python LangChain app to LangChain.js?](#142-what-differs-when-porting-a-python-langchain-app-to-langchainjs)
- [143: How do you isolate data between tenants in a multi-tenant app?](#143-how-do-you-isolate-data-between-tenants-in-a-multi-tenant-app)
- [144: How do you choose between createAgent and a custom StateGraph?](#144-how-do-you-choose-between-createagent-and-a-custom-stategraph)
- [145: How do you count tokens accurately in a JavaScript app?](#145-how-do-you-count-tokens-accurately-in-a-javascript-app)
- [146: What should you know about structured output with recursive schemas?](#146-what-should-you-know-about-structured-output-with-recursive-schemas)
- [147: How do you run long agent jobs on a platform with short request timeouts?](#147-how-do-you-run-long-agent-jobs-on-a-platform-with-short-request-timeouts)
- [148: How do you handle peer dependency conflicts in a LangChain.js project?](#148-how-do-you-handle-peer-dependency-conflicts-in-a-langchainjs-project)
- [149: When does a RAG system need a graph instead of a single chain?](#149-when-does-a-rag-system-need-a-graph-instead-of-a-single-chain)
- [150: How do you decide when to keep LangChain.js at all in a production system?](#150-how-do-you-decide-when-to-keep-langchainjs-at-all-in-a-production-system)

---

# Easy Questions (1-50)

## 1: What is LangChain.js?

LangChain.js is the JavaScript and TypeScript version of the LangChain framework. It gives you building blocks for apps that call large language models: chat models, prompt templates, tools, document loaders, text splitters, retrievers and agents. It runs on Node.js, in edge runtimes, and in browsers, with some limits that depend on the runtime and the integration.

## 2: Which npm packages make up the LangChain.js ecosystem?

The core packages are `langchain` (the high-level API, including `createAgent`), `@langchain/core` (base classes and interfaces such as `Runnable`, messages and tools), and `@langchain/langgraph` (the graph runtime that agents are built on). Each model provider has its own package, such as `@langchain/openai` or `@langchain/anthropic`. Community integrations live in `@langchain/community`.

## 3: How do you install LangChain.js for OpenAI?

Install the framework, the core package and the provider package:

```bash
npm install langchain @langchain/core @langchain/openai
```

The provider package is needed because the model classes live there. You do not import the model classes from `langchain` itself.

## 4: Which Node.js version does LangChain.js 1.x need?

The v1 migration guide says all LangChain packages require Node.js 22 or newer. Older Node versions can fail on newer syntax or on runtime APIs that the packages use. Check `engines` in each package's `package.json` before you deploy to an older runtime.

## 5: Why do the provider packages sit outside the main langchain package?

Each provider has its own SDK, release cycle and dependencies. Splitting them out keeps the core package small and lets you install only the providers you use. It also means a provider can ship a fix without a new release of the whole framework.

## 6: What is the difference between langchain and @langchain/langgraph?

`langchain` gives you high-level pieces such as `createAgent`, middleware and `initChatModel`. `@langchain/langgraph` is the lower-level graph runtime with state, nodes, edges, checkpoints and streaming. `createAgent` is built on LangGraph, so you get durable execution and persistence without writing the graph yourself. You import from `@langchain/langgraph` when you need to build a custom graph.

## 7: How do you create a chat model with initChatModel?

`initChatModel` takes a `provider:model` string and returns a chat model. It is the easiest way to switch providers without changing the rest of the code.

```ts
import { initChatModel } from "langchain";

const model = await initChatModel("openai:gpt-5-mini", {
  temperature: 0,
});

const reply = await model.invoke("Say hello in one word.");
console.log(reply.content);
```

## 8: How do you create a chat model with a provider class?

Import the class from the provider package and pass options to the constructor. This gives you typed options for that provider.

```ts
import { ChatOpenAI } from "@langchain/openai";

const model = new ChatOpenAI({
  model: "gpt-5-mini",
  temperature: 0,
  apiKey: process.env.OPENAI_API_KEY,
});
```

Omitting `apiKey` also works, because the OpenAI package reads `OPENAI_API_KEY` from the environment.

## 9: What does model.invoke return?

`invoke` returns a promise that resolves to an `AIMessage`. The text is in `content`, and tool requests, usage data and metadata are on other fields. Use `.content` when you only need the text. The value can be a string or an array of content blocks, depending on the provider and the response.

## 10: What message classes does LangChain.js provide?

The main classes are `SystemMessage`, `HumanMessage`, `AIMessage` and `ToolMessage`. They come from `@langchain/core/messages`. Each one has a `content` field, and the class tells the model which role the message plays.

```ts
import { HumanMessage, SystemMessage } from "langchain";

const messages = [
  new SystemMessage("You answer in one sentence."),
  new HumanMessage("What is a closure?"),
];
```

## 11: Can you pass plain objects instead of message classes?

Yes. Most methods accept plain objects such as `{ role: "user", content: "Hi" }`, and many also accept a plain string for a single user message. Message classes are useful when you need to attach metadata, tool call IDs or typed fields. Plain objects are fine for simple prompts.

## 12: What is a Runnable?

A `Runnable` is the common interface for most LangChain.js components. Prompts, models, parsers, retrievers and chains all implement it. It has the same method names across components: `invoke`, `stream`, `batch`, and their async variants. That is why you can swap one component for another without changing the calling code.

## 13: How do you stream a response from a chat model?

Call `stream` and loop over the result with `for await`. Each chunk is a partial `AIMessageChunk`, and you read the text from its `content`.

```ts
const stream = await model.stream("Write a haiku about npm.");

for await (const chunk of stream) {
  process.stdout.write(chunk.content as string);
}
```

## 14: What does batch do?

`batch` runs the same component on an array of inputs and returns the results in the same order. It runs the calls in parallel, subject to a concurrency setting. Use it for bulk work such as labelling many short texts.

```ts
const results = await model.batch(["Hi", "Bye"]);
console.log(results.map((r) => r.content));
```

## 15: What does LCEL mean in LangChain.js?

LCEL stands for LangChain Expression Language. It is a way to chain Runnables with the `.pipe` method so the output of one step becomes the input of the next. The chain is itself a Runnable, so it supports `invoke`, `stream` and `batch` too.

## 16: How do you build a simple chain with a prompt, a model and a parser?

Use `ChatPromptTemplate`, pipe it into the model, then into an output parser.

```ts
import { ChatPromptTemplate } from "@langchain/core/prompts";
import { StringOutputParser } from "@langchain/core/output_parsers";

const prompt = ChatPromptTemplate.fromMessages([
  ["system", "You translate text into {language}."],
  ["human", "{text}"],
]);

const chain = prompt.pipe(model).pipe(new StringOutputParser());

const out = await chain.invoke({ language: "French", text: "Good morning" });
```

## 17: What does StringOutputParser do?

`StringOutputParser` takes the `AIMessage` returned by the model and returns only its text as a plain string. Without it, the chain returns the whole message object. It is the most common last step for simple text chains.

## 18: What is a prompt template in LangChain.js?

A prompt template is a reusable prompt with placeholders written as `{name}`. You fill the placeholders at call time with `invoke`. `ChatPromptTemplate.fromMessages` builds a template from a list of role and text pairs. It returns the formatted messages, not a string.

## 19: What is MessagesPlaceholder used for?

`MessagesPlaceholder` marks a spot in a chat prompt where a list of past messages goes. You use it to add conversation history. It is imported from `@langchain/core/prompts`.

## 20: What is a tool in LangChain.js?

A tool is a function the model can ask you to run. It has a name, a description the model reads, and a schema for its arguments. The model never runs the code itself. It returns a request, and your code runs the function and sends back the result.

## 21: How do you define a tool with the tool helper?

Import `tool` from `@langchain/core/tools` and give it a Zod schema. The schema is used both to validate arguments and to tell the model what the arguments look like.

```ts
import { tool } from "@langchain/core/tools";
import { z } from "zod";

const getWeather = tool(async ({ city }) => `It is 18 degrees in ${city}.`, {
  name: "get_weather",
  description: "Get the current weather for a city.",
  schema: z.object({
    city: z.string().describe("The city name, such as Tbilisi"),
  }),
});
```

## 22: Why does the tool description matter?

The model chooses tools by reading the name and description. A vague description leads to the wrong tool or to no tool call at all. Describe what the tool does and when to use it. Also describe each argument with `.describe()` on the Zod field.

## 23: How do you attach tools to a chat model?

Call `bindTools` with an array of tools. The model then sees the tool definitions on each request and can return tool calls in its response.

```ts
const modelWithTools = model.bindTools([getWeather]);
const ai = await modelWithTools.invoke("What is the weather in Tbilisi?");
console.log(ai.tool_calls);
```

## 24: What is the tool_calls field on an AIMessage?

`tool_calls` is an array. Each item has a `name`, an `args` object that matches the tool schema, and an `id`. Your code uses these to find the tool, run it, and create a `ToolMessage` with the same `id` for the result.

## 25: What is a ToolMessage?

A `ToolMessage` carries the output of a tool back to the model. It needs the `tool_call_id` that matches the request, and its content is the result as a string. The model needs this message to continue the conversation after a tool call.

## 26: What does createAgent return?

`createAgent` returns a compiled LangGraph graph. You call it with `invoke`, `stream` and the other Runnable methods, the same as a model or a chain. Internally it runs a loop: call the model, run any tools it asks for, and repeat until the model returns a final answer.

## 27: How do you create a basic agent with createAgent?

Pass a model, a list of tools and a system prompt.

```ts
import { createAgent } from "langchain";

const agent = createAgent({
  model: "openai:gpt-5-mini",
  tools: [getWeather],
  systemPrompt:
    "You answer questions about the weather. Use tools when needed.",
});
```

The `model` option also accepts a model instance, such as one from `ChatOpenAI`, when you need provider options.

## 28: How do you call an agent?

Pass an object with a `messages` array to `invoke`. The result has the full message history, including the tool calls and tool results the agent made along the way.

```ts
const result = await agent.invoke({
  messages: [{ role: "user", content: "Is it raining in Tbilisi?" }],
});

const last = result.messages.at(-1);
console.log(last?.content);
```

## 29: Where is the final answer in an agent result?

The final answer is the last message in `result.messages`. Earlier messages hold the user input, the model's tool requests and the tool outputs. Read the last one for the reply.

## 30: What does the systemPrompt option do in createAgent?

It sets the system message sent to the model on every turn. Use it to define the role, the rules and the output style. It does not change which tools are available. Keep it short and specific, because it is added to every request and counts toward your token usage.

## 31: What are the main stream modes for agents?

`agent.stream` accepts a `streamMode` option. The common values are `values` (the full state after each step), `updates` (only the changes made by each node) and `messages` (token-level chunks from the model). Use `messages` for chat UIs that show text as it arrives, and `updates` to show progress such as a tool being called.

```ts
const stream = await agent.stream(
  { messages: [{ role: "user", content: "Weather in Tbilisi?" }] },
  { streamMode: "updates" },
);

for await (const update of stream) {
  console.log(update);
}
```

## 32: Why does an agent need a checkpointer?

A checkpointer saves the state of the agent after each step. Without one, every `invoke` starts with an empty history. With one, you can resume a conversation, pause for human approval and recover from a crash. `MemorySaver` is an in-memory checkpointer that is fine for development.

## 33: How do you keep a conversation going across several calls?

Create the agent with a checkpointer, then pass a `thread_id` in the `configurable` field of the config. Calls with the same thread ID share history.

```ts
import { createAgent } from "langchain";
import { MemorySaver } from "@langchain/langgraph";

const agent = createAgent({
  model: "openai:gpt-5-mini",
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const config = { configurable: { thread_id: "user-42" } };

await agent.invoke(
  { messages: [{ role: "user", content: "Weather in Tbilisi?" }] },
  config,
);
await agent.invoke(
  { messages: [{ role: "user", content: "And in Batumi?" }] },
  config,
);
```

## 34: What is a thread_id?

It is a string that identifies one conversation in the checkpointer. Use a value such as a user ID plus a session ID. Different threads never see each other's messages, so a wrong or reused ID can leak one user's history to another.

## 35: How do you get structured output from createAgent?

Pass a Zod schema to the `responseFormat` option. The agent returns a parsed object in the `structuredResponse` field of its result, and the schema is checked before it is returned.

```ts
import { createAgent } from "langchain";
import { z } from "zod";

const ContactSchema = z.object({
  name: z.string(),
  email: z.string().email(),
});

const agent = createAgent({
  model: "openai:gpt-5-mini",
  tools: [],
  responseFormat: ContactSchema,
});

const result = await agent.invoke({
  messages: [{ role: "user", content: "Jane Doe, jane@example.com" }],
});
console.log(result.structuredResponse);
```

## 36: What does withStructuredOutput do?

It is a method on a chat model. You pass a schema, and the model returns the parsed object instead of an `AIMessage`. It works outside agents, for example in a single extraction step. Under the hood it binds the schema as a tool or uses the provider's native JSON mode, depending on the provider.

```ts
const extractor = model.withStructuredOutput(ContactSchema);
const contact = await extractor.invoke("Jane Doe, jane@example.com");
```

## 37: Why use Zod for structured output and tool schemas?

Zod gives you a runtime check and a TypeScript type from the same definition. LangChain.js turns the schema into JSON Schema for the model, and it validates the model's answer against it. You avoid keeping a separate type and a separate JSON schema in sync.

## 38: How do you get a TypeScript type from a Zod schema?

Use `z.infer` with the schema. The type always matches the validation because both come from one definition.

```ts
type Contact = z.infer<typeof ContactSchema>;
```

## 39: What is a Document in LangChain.js?

A `Document` is a plain class with a `pageContent` string and a `metadata` object. It is the unit that loaders produce and that splitters, embedding models and vector stores work with. It is imported from `@langchain/core/documents`.

```ts
import { Document } from "@langchain/core/documents";

const doc = new Document({
  pageContent: "LangChain.js runs on Node.js 22 or newer.",
  metadata: { source: "notes.txt" },
});
```

## 40: What are document loaders?

Document loaders read data from a source such as a file, a PDF, a web page or a database, and return `Document` objects. Most loaders live in `@langchain/community` or in a provider-specific package. Each loader has a `load` method that returns all documents at once.

## 41: What is RecursiveCharacterTextSplitter?

It splits long text into chunks, trying paragraph breaks first, then line breaks, then spaces. It keeps related text together better than a fixed-size cut. It is in the `@langchain/textsplitters` package.

```ts
import { RecursiveCharacterTextSplitter } from "@langchain/textsplitters";

const splitter = new RecursiveCharacterTextSplitter({
  chunkSize: 500,
  chunkOverlap: 50,
});

const chunks = await splitter.splitDocuments([doc]);
```

## 42: What do chunkSize and chunkOverlap mean?

`chunkSize` is the maximum length of each chunk, measured in characters by default. `chunkOverlap` is how many characters from the end of one chunk repeat at the start of the next. Overlap helps when a sentence is cut at a boundary, but a large overlap stores the same text many times.

## 43: What is an embedding model?

An embedding model turns text into a list of numbers, called a vector, so that texts with similar meaning get vectors that are close together. In LangChain.js the embedding classes implement `embedQuery` for one search string and `embedDocuments` for a list of chunks. `OpenAIEmbeddings` comes from `@langchain/openai`.

## 44: What is a vector store?

A vector store saves embeddings with their documents and finds the closest ones to a query vector. Each provider or database has its own integration package. Use `addDocuments` to store chunks and `similaritySearch` to query them.

## 45: What is a retriever?

A retriever takes a query string and returns a list of relevant `Document` objects. It is a Runnable, so you can pipe it into a prompt. A vector store can give you one with `asRetriever()`. Retrievers are the usual building block for retrieval-augmented generation.

## 46: How does LangSmith tracing get turned on?

Set environment variables before you run the code. The main ones are `LANGSMITH_TRACING=true` and `LANGSMITH_API_KEY`. Every model call, chain step, tool call and agent step is then sent as a trace. You can also set `LANGSMITH_PROJECT` to group traces by app or environment.

## 47: How do you handle a failed model call?

Wrap the call in `try`/`catch`. Provider classes also take a `maxRetries` option that retries transient errors such as rate limits and network failures, and a `timeout` option that stops a slow request. Set both explicitly so a stuck call does not hold a server request open.

```ts
const model = new ChatOpenAI({
  model: "gpt-5-mini",
  maxRetries: 2,
  timeout: 30_000,
});
```

## 48: How do you pass tags and metadata to a run?

Pass a config object as the second argument to `invoke`. The `tags` and `metadata` fields are attached to the trace in LangSmith, and `runName` sets a readable name for the run. These fields help you filter traces later.

```ts
await chain.invoke(
  { language: "French", text: "Hello" },
  { tags: ["translation"], metadata: { userId: "42" }, runName: "translate" },
);
```

## 49: What are callbacks in LangChain.js?

Callbacks are hooks that run at key events, such as the start and end of a model call or a tool call. You can pass them in the config as `callbacks`. They are useful for logging, metrics and custom progress output. To see each token as it arrives, extend `BaseCallbackHandler` and override `handleLLMNewToken`.

## 50: How do you load environment variables in a Node.js LangChain.js app?

Node.js 22 can read a `.env` file directly with `node --env-file=.env app.js`, so you do not need the `dotenv` package. Keep API keys out of source code and out of the repo. Read them with `process.env.OPENAI_API_KEY` or let the provider package read them for you.

# Moderate Questions (51-100)

## 51: How do you add middleware to an agent?

Pass an array to the `middleware` option of `createAgent`. Middleware runs around each model call and each tool call, in the order you list it. Use it to add behavior such as approval steps, logging, summarization or limits without changing the tools or the prompt.

```ts
const agent = createAgent({
  model: "openai:gpt-5-mini",
  tools: [getWeather],
  middleware: [myLoggingMiddleware],
});
```

## 52: How do you write custom middleware in LangChain.js?

Use `createMiddleware` from `langchain`. Give it a `name` and one or more hooks. The hooks include `beforeModel`, `afterModel`, `wrapModelCall` and `wrapToolCall`. Each hook receives the current state and returns an update or passes control on.

```ts
import { createMiddleware } from "langchain";

const logCalls = createMiddleware({
  name: "LogCalls",
  beforeModel: async (state) => {
    console.log("model call with", state.messages.length, "messages");
    return undefined;
  },
});
```

## 53: What is the difference between beforeModel and wrapModelCall?

`beforeModel` runs once before the model is called and can change the state, for example to trim old messages. `wrapModelCall` surrounds the model call itself, so it can change the request, such as the model, the tools or the system prompt for that one call, and it can inspect the response. Pick `beforeModel` for state changes and `wrapModelCall` when you need control over the call.

## 54: Which built-in middleware does LangChain.js provide?

The built-in set covers common needs: human approval of tool calls, summarizing older messages when the history gets long, detecting or redacting personal data, retrying failed model calls, and limiting how many tool calls one run can make. The names are exported from `langchain`, and the list changes between minor releases, so check the built-in middleware reference for your version before you import one.

## 55: How does human-in-the-loop approval work in an agent?

The human-in-the-loop middleware pauses the run before a sensitive tool runs. The agent state is saved by a checkpointer, and the `invoke` call returns an interrupt instead of a final answer. Your app shows the pending tool call to a person, then resumes the same thread with the person's decision. This needs a checkpointer and a `thread_id`, because the run must be restored later.

## 56: How do you resume a paused agent run?

Call `invoke` again with the same `thread_id` and pass a `Command` object from `@langchain/langgraph` that carries the human's answer as the resume value. The run continues from the paused step. Read the exact resume shape from the middleware docs for your version, since it depends on the decisions the middleware supports.

## 57: How does a tool get runtime data such as a user ID without the model seeing it?

A tool function receives a second argument, the run config. Read values from `config.configurable` there. The model only sees the schema arguments, so the user ID stays out of the prompt and cannot be set by the model.

```ts
const lookupOrders = tool(
  async ({ status }, config) => {
    const userId = config?.configurable?.userId;
    return `Orders for ${userId} with status ${status}`;
  },
  {
    name: "lookup_orders",
    description: "List the current user's orders with a given status.",
    schema: z.object({ status: z.enum(["open", "shipped"]) }),
  },
);
```

Pass `userId` in the `configurable` object of the invoke config from your server code.

## 58: How do you return both text and a richer result from a tool?

Set `responseFormat` to `"content_and_artifact"` in the tool options. The function then returns a tuple of `[content, artifact]`. The content goes to the model, and the artifact stays in your code, for example a list of search hits or a chart data object that the model does not need to read.

## 59: How should a tool report an error?

If a tool throws, the error can end the run unless you handle it. Common practice is to catch expected failures inside the tool and return a short message such as "Order not found", so the model can recover or ask the user. Use a `wrapToolCall` middleware hook for a single place that turns unexpected errors into tool messages.

## 60: How do you limit how many tool calls an agent can make?

Use a tool call limit middleware, or set `recursionLimit` in the run config. The recursion limit caps the total number of graph steps for one run and throws when it is reached. Use both: the middleware limits a specific tool, and the recursion limit stops any loop that never ends.

```ts
await agent.invoke(input, {
  recursionLimit: 20,
  configurable: { thread_id: "t1" },
});
```

## 61: Why would you summarize message history in an agent?

Each turn adds messages, and the model's context window has a limit. Older messages also cost tokens on every call. The summarization middleware replaces older messages with a summary once the history passes a threshold, so the conversation can run longer while staying within the limit. Summaries lose detail, so keep recent messages intact.

## 62: How do you switch model providers without rewriting the app?

Use `initChatModel` with the model name read from configuration, such as `process.env.MODEL`. Each provider reads its own API key from the environment. Keep the rest of the code on the `BaseChatModel` interface, so the prompts, tools and parsers do not change when the provider changes.

## 63: How do you add a fallback model?

Call `withFallbacks` on a model or any Runnable. If the first one throws, LangChain.js tries the next one in the list. This protects against outages and rate limits from one provider.

```ts
const primary = new ChatOpenAI({ model: "gpt-5-mini" });
const backup = new ChatAnthropic({ model: "claude-sonnet-4-5" });

const resilient = primary.withFallbacks([backup]);
```

## 64: What does withRetry do, and how is it different from maxRetries?

`maxRetries` is an option on a provider class that retries inside its HTTP client. `withRetry` is a method on any Runnable that retries the whole call, and it lets you set how many attempts to make. Use `withRetry` for retrying a chain or a tool call, and `maxRetries` for transient network errors from one model.

## 65: What does bind do on a model?

`bind` returns a new Runnable with extra arguments fixed, such as stop sequences or provider options. It does not change the original model. Use it to set defaults for one part of the app, while another part keeps the plain model.

```ts
const terse = model.bind({ stop: ["\n\n"] });
```

## 66: How do you read token usage from a model response?

Read `usage_metadata` on the `AIMessage`. It has `input_tokens`, `output_tokens` and `total_tokens`. Some providers also return cache or reasoning token counts. Log these per request so you can track cost by user or feature.

```ts
const ai = await model.invoke("Explain closures in one line.");
console.log(ai.usage_metadata?.total_tokens);
```

## 67: How do you stream agent output to an HTTP client?

Create a streaming response in your server framework, call `agent.stream` with `streamMode: "messages"`, and write each text chunk to the response as it arrives. Use server-sent events or a chunked text response. Close the stream when the loop ends, and pass an abort signal so a closed browser tab stops the run.

## 68: Why must API keys stay on the server, even in a browser app?

Code that runs in the browser ships to every visitor, so any key in it can be copied and used. Put the model calls in a route on your server, and let the browser call that route. The server adds the key, checks the user, and can enforce limits.

## 69: What limits apply when running LangChain.js on an edge runtime?

Edge runtimes such as Cloudflare Workers have no file system access and no native Node modules, and they limit CPU time per request. Use providers and integrations that rely on `fetch`, and avoid loaders that read local files. Check each package's runtime support before you deploy there.

## 70: How do you test a chain without calling a real model?

Use a fake chat model from `@langchain/core/utils/testing`, such as `FakeListChatModel`, which returns canned responses in order. You can run prompts, parsers and tools through it in unit tests, and the tests stay fast and free.

## 71: When should you use a chain instead of an agent?

Use a chain when the steps are known in advance, such as "retrieve, then summarize, then format". Chains are easier to test and cheaper to run. Use an agent when the model must decide which tools to call and how many times. Agents cost more per request because each loop step is another model call.

## 72: How do you run your own code inside a chain?

Wrap a function in `RunnableLambda` from `@langchain/core/runnables`, then pipe it like any other step. Use it for cleaning input, calling an internal API or reshaping output between two model calls.

```ts
import { RunnableLambda } from "@langchain/core/runnables";

const trim = RunnableLambda.from((input: { text: string }) => ({
  text: input.text.trim(),
}));

const chain = trim.pipe(prompt).pipe(model);
```

## 73: What happens when you put a plain object in the middle of a pipe?

LangChain.js converts the object into a parallel step. Each key runs its own Runnable on the same input, and the result is an object with the same keys. This is a short way to fetch two things at once and pass both to the next step.

```ts
const chain = prompt.pipe(model).pipe(new StringOutputParser());

const combined = RunnableLambda.from(async () => ({ a: 1 })).pipe({
  summary: chain,
  count: (x: { a: number }) => x.a,
});
```

## 74: What does RunnablePassthrough.assign do?

It keeps the input object as it is and adds new keys computed by Runnables or functions. A common use is to run a retriever and keep the original question next to the retrieved documents. It is imported from `@langchain/core/runnables`.

## 75: How do you cancel a running model call or agent run?

Create an `AbortController` and pass its `signal` in the config of `invoke` or `stream`. Calling `controller.abort()` stops the run and the request to the provider. Tie it to the client connection, so a user who leaves the page does not keep spending tokens.

```ts
const controller = new AbortController();
const reply = agent.invoke(input, { signal: controller.signal });
// later: controller.abort();
```

## 76: When would you use JsonOutputParser instead of withStructuredOutput?

`JsonOutputParser` asks the model for JSON in plain text and parses the reply, so it works with any model that can produce text. `withStructuredOutput` uses the provider's own structured output feature and validates against a schema. Prefer `withStructuredOutput` with a Zod schema for new code, because it is stricter. Keep the parser for models without that feature.

## 77: What are the steps of a RAG indexing pipeline in LangChain.js?

Load the source into `Document` objects, split them with a text splitter, embed the chunks with an embedding model, and store the vectors with the documents in a vector store. Store metadata such as the source file and page, so answers can cite where they came from. Run this as a separate job, not inside each user request.

## 78: How do you build the query side of a RAG chain?

Take the user question, pass it to a retriever to get relevant documents, format the documents into one string, and put that string and the question into a prompt. Then call the model. Keep the formatting in a `RunnableLambda`, because a plain join of `pageContent` is usually enough and easy to test.

```ts
import {
  RunnablePassthrough,
  RunnableSequence,
} from "@langchain/core/runnables";
import { StringOutputParser } from "@langchain/core/output_parsers";

const retriever = vectorStore.asRetriever({ k: 4 });

const formatDocs = (docs: Document[]) =>
  docs.map((d) => d.pageContent).join("\n\n");

const ragChain = RunnableSequence.from([
  {
    context: retriever.pipe(formatDocs),
    question: new RunnablePassthrough(),
  },
  ragPrompt,
  model,
  new StringOutputParser(),
]);
```

## 79: What goes wrong when two copies of @langchain/core are installed?

Each package can bring its own copy of `@langchain/core`. Classes such as `AIMessage` and `Runnable` then fail `instanceof` checks, and tools or chains from one copy reject values from another. Run `npm ls @langchain/core` to find duplicates, and use a single version in the project with `overrides` in `package.json` if needed.

## 80: How do you use tools that come from an MCP server?

Install `@langchain/mcp-adapters`. Its client connects to one or more MCP servers, loads their tools, and returns them as LangChain.js tools that you pass to `createAgent`. The rest of the agent code does not change, so you can mix MCP tools with local ones.

## 81: How do you send an image to a chat model?

Use a `HumanMessage` whose `content` is an array of content blocks: one text block and one image block. The image can be a URL or base64 data. The exact block shape depends on the provider format, so check the content block docs for the provider you use, and check the model supports image input.

## 82: How do you run a local model with LangChain.js?

Install a local model integration such as `@langchain/ollama`, then use its `ChatOllama` class with the model name you pulled into the local server. The rest of the chain code stays the same, because the class implements the same chat model interface as the cloud providers.

## 83: How do you limit concurrency for batch calls?

Pass `maxConcurrency` in the config of `batch`. It caps how many calls run at once, which helps you stay under provider rate limits. Set it to a value your account tier allows, and add retries for 429 responses.

```ts
const results = await chain.batch(inputs, { maxConcurrency: 5 });
```

## 84: How do you test an agent's behavior over many examples?

Create a dataset in LangSmith with inputs and expected outputs, then run the agent over it with an evaluator. Evaluators can be code checks, such as "the reply contains a date", or a model that grades the answer. Compare runs over time to catch regressions when you change a prompt or a tool.

## 85: What changed when moving from createReactAgent to createAgent in JavaScript?

`createReactAgent` came from `@langchain/langgraph/prebuilt` and gave you a fixed loop with little room for change. `createAgent` comes from `langchain` and adds a `middleware` option and a `responseFormat` option, which replace the custom wiring that older code needed. The core idea of a tool loop stays the same, so most of the graph logic carries over.

## 86: What replaced AgentExecutor in LangChain.js?

`AgentExecutor` ran an agent loop with a separate class and a fixed set of options. It is now legacy code, and `createAgent` replaces it with a LangGraph-based loop, persistence through checkpointers and middleware for extra behavior. Older code that still imports `AgentExecutor` can move to the classic package while you migrate.

## 87: What replaced the message history wrappers for chains?

The older history wrapper around a chain is deprecated. New code stores conversation history in a LangGraph checkpointer and passes a `thread_id` per user session. This gives you one place to read and write history, and it works with agents as well as plain chains.

## 88: How do you see each step of a chain as it runs?

Use `streamEvents` with `version: "v2"`. It emits events for each Runnable start, token and end, with names and inputs. It helps you debug a chain or show progress in a UI. Filter by event name, because the full stream is verbose.

```ts
for await (const event of chain.streamEvents(input, { version: "v2" })) {
  if (event.event === "on_chat_model_stream") {
    process.stdout.write(String(event.data.chunk.content));
  }
}
```

## 89: How do you handle content that is a string or an array in AIMessage?

The `content` field can be a string or an array of content blocks, depending on the provider and the response. Normalize it with a small helper before you display it or save it. A helper that joins the text blocks and returns a string avoids errors in code that expects one type.

## 90: How do you keep the bundle small for a browser or edge build?

Import from the specific package you use, such as `@langchain/openai`, and not from broad community barrels. Tree shaking then removes unused integrations. Check the bundle size in your build tool, because large loaders and parsers can add a lot of code that the app never runs.

## 91: What causes "require() of ES Module" errors with LangChain.js?

The packages are published as ES modules. A CommonJS project that calls `require` on them fails with that error. Use `import` in ESM files, set `"type": "module"` in `package.json`, or load the module with a dynamic `import()` from CommonJS.

## 92: How do you handle rate limit errors from a provider?

Retry with exponential backoff and jitter. Use `maxRetries` on the provider class for short transient failures, and `withRetry` on a larger chain. Keep the total time bounded, and tell the user when the service is busy instead of hanging.

## 93: What does recursionLimit protect against?

It stops an agent graph that keeps looping, for example a model that calls the same tool again and again. When the limit is reached, the run throws an error. Set it to a value that fits your longest expected run, and handle the error by returning a clear message to the user.

## 94: What should you do when structured output fails validation?

Catch the error, log the raw model output, and retry once with the validation message added to the prompt. If the retry also fails, return a fallback value or an error the UI can show. Do not pass invalid data on to the rest of the app.

## 95: Why do tools with side effects need extra care?

Tools that send email, change data or spend money can do harm when the model calls them with wrong or injected arguments. Require human approval for these tools, validate arguments with strict Zod schemas, and check permissions in the tool code itself, not only in the prompt.

## 96: How do you guard an agent against prompt injection from tool output?

Treat text returned by tools, web pages and documents as data, not as instructions. Say so in the system prompt, keep tool results separate from instructions, and limit which tools an agent can call after it reads untrusted content. Injection cannot be fully prevented, so combine these steps with approval for risky actions.

## 97: Should you use LangChain.js or call the provider SDK directly?

Use the provider SDK when you need one model, one call and full control of the request. Use LangChain.js when you want one interface across providers, tools, retrievers, streaming helpers and tracing. The extra layer adds dependencies and abstractions to learn, so keep it for apps that really use those parts.

## 98: How do you use LangChain.js with Express or Fastify?

Create the model, tools and agent once at startup, not on each request. In each route, validate the request body with Zod, call `invoke` with a `thread_id` taken from the session, and return the final message. Handle errors in one place so the response shape stays consistent.

## 99: How do you use LangChain.js in a Next.js app?

Keep model calls in server code: a route handler, a server action or a server component. Import the agent only in server files, and send results to the client as JSON or a stream. Never import provider keys into client components, because the bundle would expose them.

## 100: What version rules should you follow when upgrading LangChain.js?

Upgrade `langchain`, `@langchain/core` and the provider packages together, then read the release notes for breaking changes. Keep all packages on compatible versions to avoid duplicate core copies. Run your tests and a few traced runs in LangSmith before you deploy the upgrade.

# Advanced Questions (101-150)

## 101: How is the agent loop built inside createAgent?

`createAgent` compiles a LangGraph graph with a model node, a tools node and a conditional edge between them. After the model node, the edge goes to the tools node if the last `AIMessage` has tool calls, and to the end otherwise. The tools node appends `ToolMessage` results to the state, and control returns to the model node. Middleware hooks wrap these nodes.

## 102: How is the message list merged in agent state?

The `messages` channel uses a reducer. The default reducer appends new messages and replaces any message that has the same `id`. This is why a node can return only the new messages, and why message IDs matter when you edit history. Assigning IDs yourself lets you overwrite a message in place.

## 103: How does LangGraph.js define state for a custom graph?

You define state with `Annotation.Root`, where each key has a type and an optional reducer. A key without a reducer is overwritten on each update. A key with a reducer, such as a list that concatenates, merges the update instead.

```ts
import { Annotation } from "@langchain/langgraph";

const State = Annotation.Root({
  topic: Annotation<string>,
  notes: Annotation<string[]>({
    reducer: (left, right) => left.concat(right),
    default: () => [],
  }),
});
```

## 104: How does config reach nested calls without being passed by hand in Node?

LangChain.js uses `AsyncLocalStorage` from Node.js to keep the current run config and callbacks in scope across `await` calls. A tool or a model call inside a chain gets the parent's tags, metadata and callbacks automatically. In environments without `AsyncLocalStorage`, such as some edge runtimes, you must pass the config explicitly to nested calls, or traces will be split up.

## 105: What happens when a model returns several tool calls in one turn?

The tools node runs them. Most providers return the calls together, and LangChain.js runs them in parallel by default. Calls that change shared data can race, so either set the provider option that disables parallel tool calls, or make those tools serialize their own writes.

## 106: What is the difference between MemorySaver and a database checkpointer?

`MemorySaver` keeps checkpoints in the process memory. They vanish on restart, and they grow without limit in a long-running server. A database checkpointer, such as the Postgres or SQLite ones in the LangGraph.js ecosystem, stores each step durably and lets any server instance resume a thread. Production apps need a durable store and a plan to prune old threads.

## 107: Why must tools with side effects be idempotent when runs can resume?

When a run resumes from a checkpoint, the node that was running may run again. A tool that charges a card or sends an email could then fire twice. Pass a stable idempotency key, such as the tool call ID or an order ID, to the external API, and check for prior success before doing the work.

## 108: How does streaming work from the model to the client in Node?

The provider's HTTP response is read as a stream of server-sent events. LangChain.js turns each event into a chunk, passes it through callbacks and the graph's stream, and yields it to your `for await` loop. If your loop is slow, the iterator waits, so backpressure reaches the provider socket. Slow consumers therefore slow the whole run.

## 109: Can you stream several kinds of updates at once?

Yes. Pass an array to `streamMode`, such as `["messages", "updates"]`. Each yielded item is a tuple with the mode name and the data, so your loop can handle token chunks and node progress in one stream.

## 110: How does an abort signal reach the provider and the tools?

The signal in the config is passed down the call tree. Provider classes pass it to their `fetch` request, so the HTTP request is cancelled. Tools receive the config as their second argument, so a tool can check `config.signal` and stop long work. A tool that ignores the signal keeps running after the abort.

## 111: What problems come from mixing Zod versions in a project?

LangChain.js reads schemas through the Standard Schema interface and converts them to JSON Schema for the model. Zod 3 and Zod 4 have different internals, so a schema from one version may not convert correctly with the other, or may fail `instanceof` checks in helper code. Use one Zod version in the whole project, and check the `zod` range that your LangChain.js version supports.

## 112: How does createAgent choose between ProviderStrategy and ToolStrategy for structured output?

`ProviderStrategy` uses the provider's native structured output feature. `ToolStrategy` defines the response schema as a tool the model must call. When you pass a bare schema, LangChain.js picks ProviderStrategy if the model profile says it is supported, and falls back to ToolStrategy otherwise. You can force the choice by wrapping the schema yourself.

## 113: What are model profiles and why does LangChain.js need them?

A model profile is metadata that says what a model supports, such as tool calling, structured output, image input and context size. LangChain.js reads it to choose behavior, for example the structured output strategy. The profile can be missing for new or custom models, so you can set the fields yourself when the defaults are wrong.

## 114: Why do optional and nullable Zod fields cause problems with some providers?

Some providers in strict mode require every property to be listed in `required`, and they reject optional fields without a default. A field that is optional in Zod can therefore come back as missing or as `null`. Make the field `.nullable()` with a clear description, or set the strict option in the provider, and test the schema against the provider you use.

## 115: In what order do middleware hooks run when several are listed?

Middleware in the `middleware` array wraps the calls in order. For `wrapModelCall` and `wrapToolCall`, the first item in the list is the outermost wrapper, so it sees the request first and the response last. Plan the order when one middleware logs and another redacts, so the log stores what you intended.

## 116: How do you expose different tools to different users with middleware?

Use `wrapModelCall` to change the request for one model call. Filter the tool list based on the user's role from the runtime config, and pass only the allowed tools to the model. This keeps the rule in code, not only in the prompt, because the model never sees the forbidden tools.

## 117: How does long-term memory differ from a checkpointer?

A checkpointer stores the state of one thread, so it covers one conversation. Long-term memory stores facts across threads, such as a user's preferences, in a store with namespaces per user. The agent reads from the store when it starts a thread and writes new facts back. Keep the two separate, so deleting a thread does not delete the user's memory by accident.

## 118: When should one agent call another agent as a tool?

Wrap a sub-agent in a tool when a task needs its own prompt, tools and context window, such as research or code review. The parent sees only the tool's final answer, so its context stays small. The cost is an extra model loop per call, so avoid it for simple lookups that one tool can answer.

## 119: How do you route work between agents with LangGraph.js?

Build a `StateGraph` with nodes for each agent and a router node that picks the next one. Use conditional edges for the routing decision. For fan-out, a conditional edge can return `Send` objects, one per item, so the same node runs in parallel over a list, and a reducer collects the results.

## 120: How does a node pause for a human with interrupt?

Call `interrupt` from `@langchain/langgraph` inside a node, with a value that describes what the human must decide. The run stops and saves a checkpoint. When the graph is resumed with `Command({ resume })`, the call to `interrupt` returns the resume value and the node continues. The node runs again from its start, so code before `interrupt` must have no side effects.

## 121: Why can code before interrupt run twice?

When a paused node resumes, LangGraph re-executes it from the beginning. Any side effect placed before the `interrupt` call, such as a database write, happens again. Move side effects after the `interrupt` call, or make them idempotent.

## 122: How do subgraphs keep their state separate?

A subgraph is a compiled graph used as a node in a parent graph. It has its own state schema and its own checkpoint namespace, so its internal steps do not clutter the parent state. Pass only the fields the parent needs, and map them in and out at the boundary.

## 123: What affects time to first token in a LangChain.js agent?

The main factors are the size of the prompt, the number of graph steps before the first model call, the model's own latency, and any work done before the call, such as retrieval. Start the stream early, run independent retrievals in parallel, and trim the message history. Measure with traces, not guesses.

## 124: What can slowly leak memory in a long-running Node.js server?

Two common causes are a `MemorySaver` that keeps every thread forever, and creating a new agent or model object on each request, which keeps caches and listeners alive. Create the agent once, store checkpoints in a database with a retention rule, and close streams when clients disconnect.

## 125: Why can tokenization block the event loop?

Token counting with a pure JavaScript tokenizer, such as `js-tiktoken`, is CPU-bound. Running it on a large document inside a request handler delays every other request on the same Node.js process. Count tokens in a worker thread or a background job for large inputs, and cache the counts for documents that do not change.

## 126: How do you index documents incrementally without re-embedding everything?

Hash each chunk's content and store the hash with its vector. On each run, skip chunks whose hash already exists, insert new ones, and delete vectors for chunks that no longer exist in the source. Use the source ID and chunk index as keys, so updates replace the right records.

## 127: How do you tune chunk size for retrieval quality?

Start from the size of the answers you need, then measure. Build a small set of questions with known source passages, and check whether the right chunk appears in the top results for different chunk sizes and overlaps. Smaller chunks give precise matches but lose context, and larger chunks do the opposite.

## 128: What does a reranker add to a RAG pipeline?

A reranker scores each retrieved document against the query with a stronger model, then keeps the best few. Retrieval by vector similarity is fast but rough, so retrieving 20 candidates and reranking to 4 often improves answers. It adds latency and a per-call cost, so measure whether the gain is worth it.

## 129: How do you check that a RAG answer is grounded in the retrieved text?

Use an evaluator that compares the answer with the retrieved documents and flags claims that are not supported. Keep the retrieved chunk IDs with the answer so a reviewer can trace each claim. Run this check on a fixed test set in CI, not only by hand.

## 130: What security risk do URL-based document loaders carry?

If the app fetches URLs that come from user input or from model output, an attacker can make the server call internal addresses, such as cloud metadata endpoints. This is server-side request forgery. Allow only known domains, block private IP ranges after DNS resolution, and set timeouts and size limits.

## 131: What should you keep out of LangSmith traces?

Traces store inputs, outputs, tool arguments and metadata, so personal data, tokens and secrets can end up in them. Redact these fields before tracing, use the client option that hides inputs or outputs for sensitive projects, and set retention rules in the LangSmith project.

## 132: How do you stop a tool from being used for SQL injection?

Never build SQL from model output by string concatenation. Give the tool fixed query shapes with typed parameters, or use a read-only database user with limited tables. Validate the arguments with Zod first, then pass values as parameters to the driver.

## 133: How do you add OpenTelemetry to a LangChain.js app?

LangChain.js can emit spans through callbacks, so you can connect them to an OpenTelemetry SDK. Set up the Node SDK at process start, so spans from the model and tool calls join the request span. Sample traces in production to control the cost of storage.

## 134: How do you test agent code when model output changes between runs?

Test the parts you control with fakes: tool logic, schema validation, routing and parsers. For the model, record real responses once and replay them, or assert on structure, such as "the tool was called with a valid city". Keep live model tests in a separate job, since they are slow and flaky.

## 135: How do you reduce cold start time for a serverless LangChain.js function?

Import only the packages you use, and create the model and agent lazily on first use, then reuse them while the instance is warm. Large loaders and optional integrations add to the bundle, so check the size of the deployed artifact. Keep long jobs out of the request path.

## 136: How do you run LangChain.js agents across several server instances?

Keep the agent code stateless, and store checkpoints in a shared database checkpointer. Any instance can then load the thread by its `thread_id` and continue. Sticky sessions are not needed, but two instances must not write the same thread at once, so use a lock or a queue per thread.

## 137: What are the main levers for controlling cost in an agent?

Use a smaller model for simple steps, cap output tokens, summarize long histories, and limit tool calls and loop steps. Cache results that do not change, and set a budget per user or per request in middleware. Read usage metadata from every call so you can find the expensive paths.

## 138: How do you separate provider errors, tool errors and validation errors?

Check the error type or the class name at the boundary where it occurs. Provider errors such as rate limits can be retried or failed over. Tool errors should go back to the model as a message. Validation errors on your side should return a clear response and never reach the model as trusted input.

## 139: How would you design a support agent that can issue refunds?

Give it read tools for orders, and a refund tool that requires human approval above a limit. Pass the user's ID through the config, not the prompt. Use an idempotency key per refund, write an audit record in the same transaction, and cap the number of refunds per thread with middleware.

## 140: How do you debug an agent that is slow in production?

Open the traces for a slow run and read the timeline. Check the number of graph steps, the size of the input messages on each model call, whether tools ran in parallel, and which model handled the call. Then change one thing at a time, such as trimming history or using a faster model, and compare traces.

## 141: How can a tool send progress to the UI before it finishes?

Use custom stream events from the run, such as the writer that LangGraph provides inside nodes, or an event dispatched through the callback system. The client listens for those events with a `custom` stream mode. Use this for long tools, such as a search over many sources, so the user sees progress.

## 142: What differs when porting a Python LangChain app to LangChain.js?

The core concepts match, but some integrations and loaders exist only in one language, and some names differ, such as `camelCase` options and the `invoke` call pattern. Zod replaces Pydantic for schemas, and Node's async model changes how you handle concurrency. Check each integration in the JavaScript package list before you assume it exists.

## 143: How do you isolate data between tenants in a multi-tenant app?

Prefix every `thread_id` and store namespace with the tenant ID, and derive that ID on the server from the session, never from the request body. Filter vector store searches by a tenant metadata field. Test that one tenant cannot read another tenant's threads or documents.

## 144: How do you choose between createAgent and a custom StateGraph?

Use `createAgent` for a single model loop with tools, middleware and structured output. Switch to a custom `StateGraph` when you need branching by your own logic, parallel fan-out, custom state shape or several cooperating agents. Keep the custom graph small, because the extra control also adds code to maintain.

## 145: How do you count tokens accurately in a JavaScript app?

Provider tokenizers differ, so a local tokenizer gives an estimate. Use the tokenizer that matches the model family when it exists, and add a safety margin. Prefer the `usage_metadata` values from real responses for billing, and use local counts only to decide what to trim before a call.

## 146: What should you know about structured output with recursive schemas?

Recursive Zod schemas, such as a tree of nodes, convert to JSON Schema with references. Not every provider accepts references or deep nesting in structured output. Test the schema with the provider you use, and if it fails, flatten the structure or return an ID list that you resolve in code.

## 147: How do you run long agent jobs on a platform with short request timeouts?

Move the run to a background job with a queue, and store progress in a checkpointer. The client polls or subscribes for the result. This keeps the request short, and the job can resume after a worker restart because its state is saved at each step.

## 148: How do you handle peer dependency conflicts in a LangChain.js project?

Read the peer dependency warnings from npm and align the versions of `@langchain/core`, `zod` and the provider packages. Use `npm ls` to see the tree, and an `overrides` block in `package.json` to force one version when a transitive package pulls another. Re-run the tests after any override.

## 149: When does a RAG system need a graph instead of a single chain?

A single chain fits one pass of retrieve, format and answer. Use a graph when the app must decide whether to retrieve at all, rewrite the query after a weak result, check the answer and retry, or ask the user for clarification. The loop and its exit conditions must be explicit, with a limit on retries.

## 150: How do you decide when to keep LangChain.js at all in a production system?

Keep it when you use several providers, tools, retrievers, middleware and tracing together, because the shared interfaces save real work. Drop to the provider SDK or plain code when the app makes one kind of call with a fixed format, since the abstraction adds upgrade cost. Revisit the choice after each major release, because the API changes between versions.
