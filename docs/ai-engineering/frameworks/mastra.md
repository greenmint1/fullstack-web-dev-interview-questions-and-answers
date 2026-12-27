# Mastra Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Mastra, the open-source TypeScript framework for AI agents, tools, workflows, memory, RAG, evals and observability: 50 easy, 50 moderate and 50 advanced. The answers target the 1.x line of `@mastra/core`, which is the current major version at the time of writing. Code examples use TypeScript with ES module imports, and APIs can change between minor releases, so check the official docs before you rely on a detail.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Mastra?](#1-what-is-mastra)
- [2: How do you install Mastra in a new project?](#2-how-do-you-install-mastra-in-a-new-project)
- [3: What is an agent in Mastra?](#3-what-is-an-agent-in-mastra)
- [4: How do you create a basic agent?](#4-how-do-you-create-a-basic-agent)
- [5: How do you ask an agent a question?](#5-how-do-you-ask-an-agent-a-question)
- [6: What is the difference between generate and stream on an agent?](#6-what-is-the-difference-between-generate-and-stream-on-an-agent)
- [7: What is a tool in Mastra?](#7-what-is-a-tool-in-mastra)
- [8: How do you create a tool?](#8-how-do-you-create-a-tool)
- [9: How do you give a tool to an agent?](#9-how-do-you-give-a-tool-to-an-agent)
- [10: What is the Mastra class and what does it do?](#10-what-is-the-mastra-class-and-what-does-it-do)
- [11: Why do you register agents with the Mastra class?](#11-why-do-you-register-agents-with-the-mastra-class)
- [12: What is a workflow in Mastra?](#12-what-is-a-workflow-in-mastra)
- [13: How do you create a simple workflow?](#13-how-do-you-create-a-simple-workflow)
- [14: How do you run a workflow?](#14-how-do-you-run-a-workflow)
- [15: What does the commit call do in a workflow?](#15-what-does-the-commit-call-do-in-a-workflow)
- [16: What does the input schema do on a step?](#16-what-does-the-input-schema-do-on-a-step)
- [17: What is the dev playground?](#17-what-is-the-dev-playground)
- [18: How do you start the dev server and playground?](#18-how-do-you-start-the-dev-server-and-playground)
- [19: What is the Mastra server?](#19-what-is-the-mastra-server)
- [20: How do you build a Mastra project for production?](#20-how-do-you-build-a-mastra-project-for-production)
- [21: What is memory in Mastra?](#21-what-is-memory-in-mastra)
- [22: How do you give an agent memory?](#22-how-do-you-give-an-agent-memory)
- [23: What do thread id and resource id mean?](#23-what-do-thread-id-and-resource-id-mean)
- [24: What is the storage option in Mastra?](#24-what-is-the-storage-option-in-mastra)
- [25: What is RAG and how does Mastra support it?](#25-what-is-rag-and-how-does-mastra-support-it)
- [26: What is an evaluation (eval) in Mastra?](#26-what-is-an-evaluation-eval-in-mastra)
- [27: What is a scorer?](#27-what-is-a-scorer)
- [28: Why would you use an LLM-based scorer?](#28-why-would-you-use-an-llm-based-scorer)
- [29: What is MCP and how does Mastra use it?](#29-what-is-mcp-and-how-does-mastra-use-it)
- [30: How do you connect an agent to an MCP server?](#30-how-do-you-connect-an-agent-to-an-mcp-server)
- [31: What is an input processor or output processor?](#31-what-is-an-input-processor-or-output-processor)
- [32: What is observability in Mastra?](#32-what-is-observability-in-mastra)
- [33: What is a trace and a span?](#33-what-is-a-trace-and-a-span)
- [34: How do you send Mastra traces to an external tool?](#34-how-do-you-send-mastra-traces-to-an-external-tool)
- [35: What is the difference between an agent and a workflow in Mastra?](#35-what-is-the-difference-between-an-agent-and-a-workflow-in-mastra)
- [36: Can an agent run inside a workflow step?](#36-can-an-agent-run-inside-a-workflow-step)
- [37: What is the Zod library and why does Mastra use it?](#37-what-is-the-zod-library-and-why-does-mastra-use-it)
- [38: What is structured output from an agent?](#38-what-is-structured-output-from-an-agent)
- [39: How do you get structured output from an agent?](#39-how-do-you-get-structured-output-from-an-agent)
- [40: What is the difference between a tool and a workflow step?](#40-what-is-the-difference-between-a-tool-and-a-workflow-step)
- [41: What does the description of a tool do?](#41-what-does-the-description-of-a-tool-do)
- [42: How do you install a model provider in Mastra?](#42-how-do-you-install-a-model-provider-in-mastra)
- [43: What is the Mastra CLI?](#43-what-is-the-mastra-cli)
- [44: What is a Mastra project folder structure?](#44-what-is-a-mastra-project-folder-structure)
- [45: How do you test an agent in Mastra?](#45-how-do-you-test-an-agent-in-mastra)
- [46: How do tool calls appear in generate and stream results?](#46-how-do-tool-calls-appear-in-generate-and-stream-results)
- [47: What is a thread in Mastra?](#47-what-is-a-thread-in-mastra)
- [48: What is the difference between short-term and long-term memory?](#48-what-is-the-difference-between-short-term-and-long-term-memory)
- [49: What is the lastMessages option?](#49-what-is-the-lastmessages-option)
- [50: Why is it useful that Mastra is written in TypeScript?](#50-why-is-it-useful-that-mastra-is-written-in-typescript)

### Moderate Questions (51-100)

- [51: How do you run several steps at the same time in a workflow?](#51-how-do-you-run-several-steps-at-the-same-time-in-a-workflow)
- [52: How do you choose a path in a workflow?](#52-how-do-you-choose-a-path-in-a-workflow)
- [53: What does map do in a workflow?](#53-what-does-map-do-in-a-workflow)
- [54: What is suspend and resume in a workflow?](#54-what-is-suspend-and-resume-in-a-workflow)
- [55: How do you share data between steps without passing it along the chain?](#55-how-do-you-share-data-between-steps-without-passing-it-along-the-chain)
- [56: How do you handle errors in a workflow step?](#56-how-do-you-handle-errors-in-a-workflow-step)
- [57: How do you check the status of a workflow run?](#57-how-do-you-check-the-status-of-a-workflow-run)
- [58: What is the difference between a step and a nested workflow?](#58-what-is-the-difference-between-a-step-and-a-nested-workflow)
- [59: How do you stream output from a workflow?](#59-how-do-you-stream-output-from-a-workflow)
- [60: How do you pass a runtime context to tools and agents?](#60-how-do-you-pass-a-runtime-context-to-tools-and-agents)
- [61: Why should you not keep user data in a global variable?](#61-why-should-you-not-keep-user-data-in-a-global-variable)
- [62: What is working memory in Mastra?](#62-what-is-working-memory-in-mastra)
- [63: What is semantic recall in memory?](#63-what-is-semantic-recall-in-memory)
- [64: What is the difference between working memory and semantic recall?](#64-what-is-the-difference-between-working-memory-and-semantic-recall)
- [65: How do you chunk a document for RAG in Mastra?](#65-how-do-you-chunk-a-document-for-rag-in-mastra)
- [66: What does the embedding step do in a RAG pipeline?](#66-what-does-the-embedding-step-do-in-a-rag-pipeline)
- [67: How do you store and search vectors in Mastra?](#67-how-do-you-store-and-search-vectors-in-mastra)
- [68: How do you use RAG search inside an agent?](#68-how-do-you-use-rag-search-inside-an-agent)
- [69: What is reranking in RAG?](#69-what-is-reranking-in-rag)
- [70: What are the main risks of a RAG tool in an agent?](#70-what-are-the-main-risks-of-a-rag-tool-in-an-agent)
- [71: How do you add a custom API route to the Mastra server?](#71-how-do-you-add-a-custom-api-route-to-the-mastra-server)
- [72: How do you add authentication to the Mastra server?](#72-how-do-you-add-authentication-to-the-mastra-server)
- [73: What is the difference between the dev server and the production server?](#73-what-is-the-difference-between-the-dev-server-and-the-production-server)
- [74: How do you deploy a Mastra app to a Node.js host?](#74-how-do-you-deploy-a-mastra-app-to-a-nodejs-host)
- [75: What does the .mastra output folder contain?](#75-what-does-the-mastra-output-folder-contain)
- [76: How do you set environment variables for a Mastra project?](#76-how-do-you-set-environment-variables-for-a-mastra-project)
- [77: How do you switch the model of an agent at runtime?](#77-how-do-you-switch-the-model-of-an-agent-at-runtime)
- [78: What is a model fallback?](#78-what-is-a-model-fallback)
- [79: How do you control how many steps an agent can take in one call?](#79-how-do-you-control-how-many-steps-an-agent-can-take-in-one-call)
- [80: How do you run an agent with a specific tool choice?](#80-how-do-you-run-an-agent-with-a-specific-tool-choice)
- [81: What is the difference between tool errors and agent errors?](#81-what-is-the-difference-between-tool-errors-and-agent-errors)
- [82: How do you let a tool call another agent?](#82-how-do-you-let-a-tool-call-another-agent)
- [83: What is a supervisor agent or multi-agent network?](#83-what-is-a-supervisor-agent-or-multi-agent-network)
- [84: How do you test a workflow?](#84-how-do-you-test-a-workflow)
- [85: How do you use a local model with Mastra?](#85-how-do-you-use-a-local-model-with-mastra)
- [86: What is the cost of agent calls and how do you control it?](#86-what-is-the-cost-of-agent-calls-and-how-do-you-control-it)
- [87: How do you handle rate limits from a model provider?](#87-how-do-you-handle-rate-limits-from-a-model-provider)
- [88: What is the difference between streaming text and streaming objects?](#88-what-is-the-difference-between-streaming-text-and-streaming-objects)
- [89: How do you stop an agent call early?](#89-how-do-you-stop-an-agent-call-early)
- [90: How do you add a scorer to an agent so it runs on outputs?](#90-how-do-you-add-a-scorer-to-an-agent-so-it-runs-on-outputs)
- [91: What is the difference between live evals and offline evals?](#91-what-is-the-difference-between-live-evals-and-offline-evals)
- [92: How do you check an agent's prompt for regressions?](#92-how-do-you-check-an-agents-prompt-for-regressions)
- [93: What is a dataset in the context of evals?](#93-what-is-a-dataset-in-the-context-of-evals)
- [94: How do you expose Mastra tools to other AI apps?](#94-how-do-you-expose-mastra-tools-to-other-ai-apps)
- [95: What is the difference between an MCP client and an MCP server in Mastra?](#95-what-is-the-difference-between-an-mcp-client-and-an-mcp-server-in-mastra)
- [96: Why might you choose PostgreSQL over LibSQL for Mastra storage?](#96-why-might-you-choose-postgresql-over-libsql-for-mastra-storage)
- [97: What is the purpose of the storage id or name in a storage adapter?](#97-what-is-the-purpose-of-the-storage-id-or-name-in-a-storage-adapter)
- [98: How do you read a previous conversation for a user in a frontend?](#98-how-do-you-read-a-previous-conversation-for-a-user-in-a-frontend)
- [99: What is the risk of trusting the resource id from the client?](#99-what-is-the-risk-of-trusting-the-resource-id-from-the-client)
- [100: How would you add a new feature to an existing Mastra app?](#100-how-would-you-add-a-new-feature-to-an-existing-mastra-app)

### Advanced Questions (101-150)

- [101: How does an agent decide to call a tool?](#101-how-does-an-agent-decide-to-call-a-tool)
- [102: What happens to the agent loop when a tool returns a huge result?](#102-what-happens-to-the-agent-loop-when-a-tool-returns-a-huge-result)
- [103: How does Mastra keep the agent state consistent when a workflow step is suspended?](#103-how-does-mastra-keep-the-agent-state-consistent-when-a-workflow-step-is-suspended)
- [104: Why should steps be idempotent?](#104-why-should-steps-be-idempotent)
- [105: How do you design a workflow so that it survives process restarts?](#105-how-do-you-design-a-workflow-so-that-it-survives-process-restarts)
- [106: How would you handle a very long-running agent task?](#106-how-would-you-handle-a-very-long-running-agent-task)
- [107: What is the difference between the request context and the workflow state?](#107-what-is-the-difference-between-the-request-context-and-the-workflow-state)
- [108: How does memory interact with concurrency?](#108-how-does-memory-interact-with-concurrency)
- [109: What are the trade-offs of semantic recall at scale?](#109-what-are-the-trade-offs-of-semantic-recall-at-scale)
- [110: How do you handle personal data in memory?](#110-how-do-you-handle-personal-data-in-memory)
- [111: How do you protect an agent from prompt injection through tools?](#111-how-do-you-protect-an-agent-from-prompt-injection-through-tools)
- [112: What guardrails does Mastra give you for model output?](#112-what-guardrails-does-mastra-give-you-for-model-output)
- [113: How do you observe the cost of a single request across agents and tools?](#113-how-do-you-observe-the-cost-of-a-single-request-across-agents-and-tools)
- [114: How does Mastra handle streaming to the client?](#114-how-does-mastra-handle-streaming-to-the-client)
- [115: What is the difference between a stream that finishes and a stream that is consumed?](#115-what-is-the-difference-between-a-stream-that-finishes-and-a-stream-that-is-consumed)
- [116: How do you avoid blocking the Node.js event loop in a tool?](#116-how-do-you-avoid-blocking-the-nodejs-event-loop-in-a-tool)
- [117: How would you scale a Mastra server horizontally?](#117-how-would-you-scale-a-mastra-server-horizontally)
- [118: What is the role of the storage layer for workflow runs?](#118-what-is-the-role-of-the-storage-layer-for-workflow-runs)
- [119: How do you migrate a Mastra project from one major version to another?](#119-how-do-you-migrate-a-mastra-project-from-one-major-version-to-another)
- [120: Why do subpath imports matter for Mastra packages?](#120-why-do-subpath-imports-matter-for-mastra-packages)
- [121: How do you debug an agent that gives a wrong answer?](#121-how-do-you-debug-an-agent-that-gives-a-wrong-answer)
- [122: How do you debug a workflow that stops in the middle?](#122-how-do-you-debug-a-workflow-that-stops-in-the-middle)
- [123: How do you test that an agent uses the right tool?](#123-how-do-you-test-that-an-agent-uses-the-right-tool)
- [124: What is a safe way to change agent instructions in production?](#124-what-is-a-safe-way-to-change-agent-instructions-in-production)
- [125: How would you design an agent for a support desk with refunds?](#125-how-would-you-design-an-agent-for-a-support-desk-with-refunds)
- [126: What are the trade-offs between an agent and a workflow for a payment flow?](#126-what-are-the-trade-offs-between-an-agent-and-a-workflow-for-a-payment-flow)
- [127: How do you handle a model that returns invalid structured output?](#127-how-do-you-handle-a-model-that-returns-invalid-structured-output)
- [128: How does Mastra fit with the Vercel AI SDK?](#128-how-does-mastra-fit-with-the-vercel-ai-sdk)
- [129: When would you pick LangGraph or another framework over Mastra?](#129-when-would-you-pick-langgraph-or-another-framework-over-mastra)
- [130: How do you keep prompts and tool schemas from drifting out of date?](#130-how-do-you-keep-prompts-and-tool-schemas-from-drifting-out-of-date)
- [131: What does the dev playground not replace?](#131-what-does-the-dev-playground-not-replace)
- [132: How do you run a Mastra app on serverless hosts?](#132-how-do-you-run-a-mastra-app-on-serverless-hosts)
- [133: What are the risks of running an agent with a shell or file tool?](#133-what-are-the-risks-of-running-an-agent-with-a-shell-or-file-tool)
- [134: How do you measure the quality of retrieval separately from the answer?](#134-how-do-you-measure-the-quality-of-retrieval-separately-from-the-answer)
- [135: What is the effect of chunk overlap in RAG?](#135-what-is-the-effect-of-chunk-overlap-in-rag)
- [136: How do you update a document in a RAG index without rebuilding everything?](#136-how-do-you-update-a-document-in-a-rag-index-without-rebuilding-everything)
- [137: How do you handle access control in RAG?](#137-how-do-you-handle-access-control-in-rag)
- [138: What is the difference between a workflow step and a tool with respect to retries?](#138-what-is-the-difference-between-a-workflow-step-and-a-tool-with-respect-to-retries)
- [139: How do you control the order of parallel branches?](#139-how-do-you-control-the-order-of-parallel-branches)
- [140: What would you check before shipping a Mastra app to production?](#140-what-would-you-check-before-shipping-a-mastra-app-to-production)
- [141: How do you monitor an agent in production?](#141-how-do-you-monitor-an-agent-in-production)
- [142: How do you handle schema evolution for stored workflow runs?](#142-how-do-you-handle-schema-evolution-for-stored-workflow-runs)
- [143: What is the purpose of the server routes versus the agent routes?](#143-what-is-the-purpose-of-the-server-routes-versus-the-agent-routes)
- [144: How do you isolate tenants in a multi-tenant Mastra app?](#144-how-do-you-isolate-tenants-in-a-multi-tenant-mastra-app)
- [145: How do you design a rate limit for an agent endpoint?](#145-how-do-you-design-a-rate-limit-for-an-agent-endpoint)
- [146: What are the trade-offs of storing embeddings in PostgreSQL with pgvector?](#146-what-are-the-trade-offs-of-storing-embeddings-in-postgresql-with-pgvector)
- [147: How do you handle a model provider outage during a workflow?](#147-how-do-you-handle-a-model-provider-outage-during-a-workflow)
- [148: What is the danger of relying on a single eval score?](#148-what-is-the-danger-of-relying-on-a-single-eval-score)
- [149: How would you explain the value of Mastra to a team that uses Express today?](#149-how-would-you-explain-the-value-of-mastra-to-a-team-that-uses-express-today)
- [150: How would you design a document Q&A agent for a large company?](#150-how-would-you-design-a-document-qa-agent-for-a-large-company)

---

# Easy Questions (1-50)

## 1: What is Mastra?

Mastra is an open-source framework for building AI applications in TypeScript. It gives you building blocks for agents, tools, workflows, memory, retrieval (RAG), evals, observability and a local dev playground. It is built by the team behind Gatsby and is aimed at JavaScript and Node.js developers who want AI features without switching to Python.

## 2: How do you install Mastra in a new project?

The quickest way is the create command, which scaffolds a project with an example agent:

```bash
npm create mastra@latest
```

You can also add it to an existing project by installing the core package and the CLI:

```bash
npm install @mastra/core
npm install -D mastra
```

## 3: What is an agent in Mastra?

An agent is an object made from the `Agent` class. It has a name, instructions (the system prompt), a model, and optionally tools and memory. When you call it with a message, the model reads the message, decides whether to call a tool, and returns a response. Agents are the main unit you build with in Mastra.

## 4: How do you create a basic agent?

```ts
import { Agent } from "@mastra/core/agent";

export const weatherAgent = new Agent({
  name: "weather-agent",
  instructions:
    "You answer questions about the weather in a short, friendly way.",
  model: "openai/gpt-4o-mini",
});
```

The model string uses the `provider/model-name` format, and the API key is read from the environment variable for that provider, such as `OPENAI_API_KEY`.

## 5: How do you ask an agent a question?

Use the `generate` method. It waits for the full answer and returns an object with the text in the `text` field:

```ts
const result = await weatherAgent.generate(
  "Is it likely to rain in Tbilisi today?",
);
console.log(result.text);
```

## 6: What is the difference between generate and stream on an agent?

`generate` returns the final result only after the model finishes. `stream` returns a stream of chunks, so you can show text as it arrives. Use `stream` for chat interfaces where waiting for the whole answer feels slow, and `generate` in background jobs or tests where you need the full result in one piece.

## 7: What is a tool in Mastra?

A tool is a function the model can call to do something outside its own knowledge, such as reading a database, calling an API or doing a calculation. Each tool has an id, a description the model reads to decide when to use it, an input schema, and an `execute` function.

## 8: How do you create a tool?

Use the `createTool` helper with a Zod schema for the input and output:

```ts
import { createTool } from "@mastra/core/tools";
import { z } from "zod";

export const getWeather = createTool({
  id: "get-weather",
  description: "Returns the current temperature for a city",
  inputSchema: z.object({ city: z.string() }),
  outputSchema: z.object({ tempC: z.number() }),
  execute: async (inputData) => {
    // Call a real weather API here
    return { tempC: 18 };
  },
});
```

## 9: How do you give a tool to an agent?

Add the tool to the `tools` object when you create the agent. The keys are the names the model sees:

```ts
export const weatherAgent = new Agent({
  name: "weather-agent",
  instructions: "Use the weather tool when the user asks about temperature.",
  model: "openai/gpt-4o-mini",
  tools: { getWeather },
});
```

## 10: What is the Mastra class and what does it do?

`Mastra` is the central object that holds your agents, workflows, tools, storage and server settings. You create one instance and register everything in it. Registering lets the dev playground, the server and the logs find your resources by name.

```ts
import { Mastra } from "@mastra/core";
import { weatherAgent } from "./agents/weather-agent";

export const mastra = new Mastra({
  agents: { weatherAgent },
});
```

## 11: Why do you register agents with the Mastra class?

Registration makes the agent available to the Mastra server, the dev playground and the tracing system. You can then get it back with `mastra.getAgent("weatherAgent")`. Agents that are not registered still work when you import and call them directly, but you lose the shared tooling.

## 12: What is a workflow in Mastra?

A workflow is a set of steps with a defined input and output, and an order you decide in code. Each step can call a model, a tool or plain code. Workflows suit tasks where you know the stages ahead of time, such as "extract data, check it, then write a summary". This is different from an agent, where the model picks the next step.

## 13: How do you create a simple workflow?

Create steps with `createStep`, chain them with `.then()`, and finish with `.commit()`:

```ts
import { createStep, createWorkflow } from "@mastra/core/workflows";
import { z } from "zod";

const doubleStep = createStep({
  id: "double",
  inputSchema: z.object({ value: z.number() }),
  outputSchema: z.object({ result: z.number() }),
  execute: async ({ inputData }) => ({ result: inputData.value * 2 }),
});

export const doubleWorkflow = createWorkflow({
  id: "double-workflow",
  inputSchema: z.object({ value: z.number() }),
  outputSchema: z.object({ result: z.number() }),
})
  .then(doubleStep)
  .commit();
```

## 14: How do you run a workflow?

Get a run object with `createRunAsync()`, then call `start()` with the input. The result has a `status` field and, on success, the output in `result`:

```ts
const run = await doubleWorkflow.createRunAsync();
const res = await run.start({ inputData: { value: 21 } });

if (res.status === "success") {
  console.log(res.result.result); // 42
}
```

## 15: What does the commit call do in a workflow?

`.commit()` finishes the chain you started with `createWorkflow` and makes the workflow ready to run. If you forget it, the workflow is not usable, so always end the chain with `.commit()`.

## 16: What does the input schema do on a step?

The input schema describes the data the step expects, and Mastra validates the data against it before the step runs. Using Zod schemas gives you type safety in TypeScript and clear errors when a caller sends the wrong shape.

## 17: What is the dev playground?

The dev playground is a local web UI that Mastra starts during development. It lets you chat with your agents, call tools, run workflows, look at traces and try evals without writing a frontend. You open it in the browser after running the dev command.

## 18: How do you start the dev server and playground?

Run this in your project folder:

```bash
npm run dev
```

The `dev` script usually runs `mastra dev`. By default the local server and playground run on port 4111, so you open `http://localhost:4111` in a browser.

## 19: What is the Mastra server?

The Mastra server exposes your agents, workflows and tools over HTTP through routes such as `/api/agents/:agentId/generate`. It is built on Hono and can be run in development or in production. Your frontend or other services can call these routes instead of importing the code directly.

## 20: How do you build a Mastra project for production?

Run the build command, then start the output:

```bash
npx mastra build
npx mastra start
```

`mastra build` bundles your code and the server into an output folder. `mastra start` runs that bundle.

## 21: What is memory in Mastra?

Memory lets an agent remember earlier messages and facts across calls. Mastra stores conversation messages per thread, and a thread is tied to a resource such as a user. When you pass the same thread id, the agent sees the earlier messages in that conversation.

## 22: How do you give an agent memory?

Create a `Memory` object from the `@mastra/memory` package with a storage backend, then pass it to the agent:

```ts
import { Agent } from "@mastra/core/agent";
import { Memory } from "@mastra/memory";
import { LibSQLStore } from "@mastra/libsql";

const memory = new Memory({
  storage: new LibSQLStore({ id: "app-store", url: "file:./mastra.db" }),
  options: { lastMessages: 10 },
});

export const supportAgent = new Agent({
  name: "support-agent",
  instructions: "You help customers with orders.",
  model: "openai/gpt-4o-mini",
  memory,
});
```

## 23: What do thread id and resource id mean?

A thread id names one conversation. A resource id names the owner of that conversation, usually a user id. You pass both in the options of a call so Mastra loads and saves the right messages:

```ts
await supportAgent.generate("Where is my order?", {
  memory: { thread: "thread-123", resource: "user-42" },
});
```

## 24: What is the storage option in Mastra?

Storage is where Mastra saves data such as threads, messages, workflow runs and traces. Storage adapters come as packages, for example `@mastra/libsql` for SQLite and LibSQL, `@mastra/pg` for PostgreSQL, and `@mastra/mongodb` for MongoDB. You set one storage object on the `Mastra` instance, and the memory and workflow features use it.

## 25: What is RAG and how does Mastra support it?

RAG (retrieval-augmented generation) means you search your own documents and give the matching text to the model with the question. Mastra has a RAG package, `@mastra/rag`, that splits documents into chunks, creates embeddings, stores vectors and runs queries. It works with vector stores such as PgVector and LibSQL vector storage. You can wrap the search in a tool so the agent calls it when needed.

## 26: What is an evaluation (eval) in Mastra?

An eval checks the quality of an agent's output, such as whether the answer is relevant, faithful to the source or free of made-up facts. Mastra runs evals with scorers. You can run them while the app is live, to watch quality over time, or in tests, to catch regressions.

## 27: What is a scorer?

A scorer is a function that reads an input and an output and returns a number between 0 and 1, sometimes with a reason. Mastra ships with some built-in scorers, and you can write your own with `createScorer` from `@mastra/core/evals`. Scorers can be attached to an agent so they run on its outputs.

## 28: Why would you use an LLM-based scorer?

Some quality checks, such as "is the tone polite", are hard to write as code. An LLM-based scorer asks a model to grade the output against a rubric. It costs more and can vary between runs, so people often combine it with simple code checks.

## 29: What is MCP and how does Mastra use it?

MCP (Model Context Protocol) is an open standard for connecting AI models to external tools and data sources. Mastra can act as an MCP client to use tools from other MCP servers, and it can expose its own tools as an MCP server through the `@mastra/mcp` package. This means one set of tools can serve many AI apps.

## 30: How do you connect an agent to an MCP server?

Create an `MCPClient` from the `@mastra/mcp` package with the servers you want to use. Each server entry sets either a command to start a local process (stdio transport) or a URL for a remote server (HTTP transport). You then load the tools the servers expose and give them to an agent. Check the current docs for the exact method names, since they have changed between releases.

## 31: What is an input processor or output processor?

Processors sit between the agent and the model. An input processor changes the messages before they go to the model, for example to remove personal data. An output processor changes the response before the user sees it, for example to check for banned words. They are useful for guardrails.

## 32: What is observability in Mastra?

Observability means you can see what happened during an agent call: the model requests, tool calls, token counts, timings and errors. Mastra records these as traces and spans. You can read them in the dev playground during development and send them to a tracing backend in production.

## 33: What is a trace and a span?

A trace is the full record of one request, such as one agent call. A span is one step inside the trace, such as a single model call or a single tool call. Spans are nested, so you can see which step took the most time and which one failed.

## 34: How do you send Mastra traces to an external tool?

You configure observability when you create the `Mastra` instance, and you choose an exporter for the backend you use. Mastra follows the OpenTelemetry ideas for spans, so many backends can receive the data. Check the current config names in the docs, since this area changes often.

## 35: What is the difference between an agent and a workflow in Mastra?

An agent lets the model choose which tools to call and when to stop. A workflow follows steps you wrote in a fixed order, and a model is only one part of a step. Use agents for open-ended tasks and workflows for known, repeatable processes where you want tests, control and lower cost.

## 36: Can an agent run inside a workflow step?

Yes. An agent can be used as a step in a workflow, so the workflow decides when the agent runs and passes it the input it needs. This lets you combine fixed stages with one model-driven stage.

## 37: What is the Zod library and why does Mastra use it?

Zod is a TypeScript library for defining schemas that check data at runtime and give you types. Mastra uses Zod for tool inputs and outputs, workflow step schemas and structured output from agents. A schema is both the validation rule and the source of the TypeScript types.

## 38: What is structured output from an agent?

Structured output means the agent returns data that matches a schema, not free text. You pass a Zod schema in the call options, and Mastra asks the model for JSON that fits it. This is useful when your code needs fields such as a list of names or a boolean, not a paragraph.

## 39: How do you get structured output from an agent?

Pass a `structuredOutput` option with a Zod schema to `generate`. The result contains a typed object you can use in code:

```ts
import { z } from "zod";

const result = await weatherAgent.generate("Describe Tbilisi weather as JSON", {
  structuredOutput: {
    schema: z.object({
      city: z.string(),
      tempC: z.number(),
    }),
  },
});

console.log(result.object);
```

## 40: What is the difference between a tool and a workflow step?

A tool is a function the model can call during a conversation, and the model decides when. A workflow step is a unit of work you place in a workflow, and your code decides when it runs. A tool can be used inside an agent, and a step can call an agent or a tool.

## 41: What does the description of a tool do?

The description is text the model reads when it picks tools. A clear description, such as "Returns the current temperature for a city in Celsius", helps the model choose the right tool and fill the input correctly. Vague descriptions often cause wrong or missing tool calls.

## 42: How do you install a model provider in Mastra?

Mastra uses the Vercel AI SDK model format under the hood, so you pass a model string like `openai/gpt-4o-mini` or `anthropic/claude-sonnet-4-5`. The provider's API key is read from its standard environment variable, such as `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`. You do not need a separate package for common providers.

## 43: What is the Mastra CLI?

The Mastra CLI is a command-line tool, installed as the `mastra` package, that runs your project. Common commands are `mastra dev` to start the local server and playground, and `mastra build` and `mastra start` for production. There is also a codemod tool to help migrate code between major versions.

## 44: What is a Mastra project folder structure?

A common layout has folders for `src/mastra` with the `index.ts` file that creates the `Mastra` instance, plus subfolders for `agents`, `tools` and `workflows`. Keeping agents and tools in their own files makes it easy to import them into the instance and into tests.

## 45: How do you test an agent in Mastra?

You can call `generate` in a test and check the output, or run evals to score the output with scorers. Tests for tools can call the tool's `execute` function directly with a known input. Mocking the model is also possible when you want fast, cheap tests that do not call a real API.

## 46: How do tool calls appear in generate and stream results?

With `generate`, you get the final text and the record of the tool calls once the run ends. With streaming, you receive tool call events while the agent works, so the UI can show progress such as "Looking up weather". Both use the same agent and tools.

## 47: What is a thread in Mastra?

A thread is a conversation, made of an ordered list of messages. It has its own id and belongs to a resource such as a user. Starting a new thread gives the agent a clean history, which is useful for separate chats.

## 48: What is the difference between short-term and long-term memory?

Short-term memory is the recent message history within a thread, usually the last several messages that get sent to the model. Long-term memory keeps facts across threads, such as user preferences, that the agent can search later. Mastra supports both as options on the memory object, so you can enable only what the app needs.

## 49: What is the lastMessages option?

`lastMessages` sets how many recent messages from the thread the agent loads for each call. A small number keeps token costs low and the context focused. A large number gives the model more history but costs more and can slow responses.

## 50: Why is it useful that Mastra is written in TypeScript?

Types let your editor show the shape of agents, tools, workflow steps and their outputs. If a tool returns a field the next step does not expect, TypeScript can catch it before you run the code. Combined with Zod schemas, this gives typed AI apps that are easier to refactor.

# Moderate Questions (51-100)

## 51: How do you run several steps at the same time in a workflow?

Use `.parallel()` with an array of steps. All of them start together, and the next step receives an object whose keys are the step ids, each holding that step's output:

```ts
export const reportWorkflow = createWorkflow({
  id: "report-workflow",
  inputSchema: z.object({ city: z.string() }),
  outputSchema: z.object({ summary: z.string() }),
})
  .parallel([weatherStep, newsStep])
  .then(summaryStep)
  .commit();
```

## 52: How do you choose a path in a workflow?

Use `.branch()`. You pass pairs of a condition function and a step. Mastra runs the step whose condition returns true, so only one path runs for each input. This is how you route, for example, short questions to one agent and long questions to another.

## 53: What does map do in a workflow?

`.map()` changes the output of the previous step into the input shape the next step expects, without writing a full new step. It is useful when two steps have slightly different schemas, and the mapping is simple, such as renaming a field.

## 54: What is suspend and resume in a workflow?

A step can pause the workflow and wait for outside input, such as a human approval, then continue later. The paused run is saved in storage, so the process can restart. You resume the run by its run id and pass the data the step was waiting for. This needs a storage adapter, since the run state must survive the pause.

## 55: How do you share data between steps without passing it along the chain?

Workflows have a state object that all steps can read and update. You define its schema when you create the workflow, then steps use it to store values such as a counter or a list of found items. Use it for shared progress data, and keep normal data flow on the input and output schemas.

## 56: How do you handle errors in a workflow step?

If a step throws, the run ends with an error status in the result. You can catch expected failures inside the step and return a value that the next step handles, or let the error stop the run. Step retries can also be set so transient failures, such as a network timeout, run again before the workflow fails.

## 57: How do you check the status of a workflow run?

Read the `status` field of the result from `run.start()`. Common values are `success`, `failed` and `suspended`. For a run that is still active, you can watch it with the watch or stream methods on the run object instead of waiting for the end.

## 58: What is the difference between a step and a nested workflow?

A step does one unit of work, such as calling an API. A nested workflow is a whole workflow used as a step inside another one. This lets you build reusable groups of steps, such as a "payment" workflow used in several larger flows.

## 59: How do you stream output from a workflow?

Create a run and call its stream method. You receive events as each step starts, finishes or emits data. This is useful for progress bars and for showing agent text while a longer flow runs.

## 60: How do you pass a runtime context to tools and agents?

Mastra has a request context object, which carries values such as the user id, locale or feature flags through a call. Tools and agents read it from their execution options. This keeps request-specific data out of global variables, which is safer when many users call the same agent.

## 61: Why should you not keep user data in a global variable?

A global value is shared by every request in the Node.js process. If two users call the same agent at the same time, one user's data can leak into the other user's answer. Passing per-request data through the call options or request context avoids this.

## 62: What is working memory in Mastra?

Working memory is a structured block of facts about a user or thread that the agent keeps up to date, such as a name, a preferred language or a current project. You define its format with a Zod schema or a template. The agent writes to it during conversations, and the content is included in later prompts.

## 63: What is semantic recall in memory?

Semantic recall finds older messages that are similar in meaning to the current question, even if they are outside the last few messages. Mastra stores embeddings for messages and runs a vector search. You turn it on in the memory options and provide an embedding model and a vector store.

## 64: What is the difference between working memory and semantic recall?

Working memory stores a small, structured set of facts the agent keeps current. Semantic recall searches past messages by meaning when a question needs them. Working memory is cheaper to read on every call, while semantic recall costs a vector search and works better for long histories.

## 65: How do you chunk a document for RAG in Mastra?

Create a document with `MDocument.fromText` or a similar helper, then call `chunk` with a strategy such as recursive splitting by size and overlap. Each chunk becomes a unit you can embed and store. Chunk size affects answer quality: very large chunks dilute the match, and very small chunks lose context.

## 66: What does the embedding step do in a RAG pipeline?

It turns each chunk into a vector of numbers that represents its meaning. Chunks with similar meaning have vectors that point the same way, so a search on the question's vector finds relevant chunks. You need the same embedding model for indexing and for querying.

## 67: How do you store and search vectors in Mastra?

Pass the embeddings and the chunk text to a vector store, such as PgVector from `@mastra/pg` or LibSQL vector storage from `@mastra/libsql`. Later, you embed the user's question with the same model and query the store for the closest matches. Return the top results to the model as context.

## 68: How do you use RAG search inside an agent?

Wrap the query in a tool. The tool embeds the question, searches the vector store and returns the matching text with source names. Then the agent can decide when to search and can cite the sources in its answer.

## 69: What is reranking in RAG?

Reranking takes the first set of search results and reorders them with a second, more precise model that compares each result with the question. It costs more time, so people often retrieve a larger set first, rerank it, and then keep only the best few.

## 70: What are the main risks of a RAG tool in an agent?

The model may call the search too often, pass a bad query, or trust a weak match. Users may also see sensitive documents if the search does not filter by permission. Limit the number of results, store the document's owner in metadata, and filter on it inside the tool.

## 71: How do you add a custom API route to the Mastra server?

Use the server options on the `Mastra` instance to add routes. Each route has a path, a method and a handler. Routes added this way run in the same Hono app as the agent routes, so you can add auth or other middleware in one place.

## 72: How do you add authentication to the Mastra server?

Mastra supports server middleware and auth options that run before the agent and workflow routes. You can check a bearer token, a session cookie or an API key there and reject requests that fail. Never leave the dev playground or the server open on a public address without auth.

## 73: What is the difference between the dev server and the production server?

The dev server, started by `mastra dev`, watches your files, reloads on change and opens the playground. The production server, started from the build output, is optimized, has no watch mode and should sit behind your own auth and logging. Do not deploy the dev command to production.

## 74: How do you deploy a Mastra app to a Node.js host?

Run `mastra build` on the machine or in your CI job, then run `mastra start` or the generated server file with Node.js. Set environment variables such as model keys and database URLs on the host. Use a persistent storage backend such as PostgreSQL, not a local file, when more than one server instance runs.

## 75: What does the .mastra output folder contain?

After a build, Mastra writes a `.mastra` folder with the bundled server and output files. You should not edit it by hand, because the next build replaces it. Add it to your `.gitignore` unless your deploy process needs it committed.

## 76: How do you set environment variables for a Mastra project?

Put keys such as `OPENAI_API_KEY` in a `.env` file during local development. Mastra's CLI loads that file when you run `mastra dev`, and the same names must be set on your host in production. Never commit `.env` to git, and never print keys in logs or traces.

## 77: How do you switch the model of an agent at runtime?

You can pass a function as the model instead of a fixed string. The function receives the request context and returns the model to use, so you can pick a cheaper model for simple users or a region-specific model for others. This keeps the agent definition in one place.

## 78: What is a model fallback?

A fallback lists more than one model for an agent, and Mastra tries the next one if the first call fails, for example because of a rate limit or an outage. It improves uptime but can change the answer style, so test each model you list.

## 79: How do you control how many steps an agent can take in one call?

Set a step limit, such as `maxSteps`, in the call options. Each step is one model call, and a tool call inside it counts too. A limit stops an agent that keeps calling tools in a loop and running up cost.

## 80: How do you run an agent with a specific tool choice?

The call options can set `toolChoice`, for example to `required` so the model must call a tool, or to a named tool so it calls that one. Use this when your code already knows which tool is needed, and let the model choose otherwise.

## 81: What is the difference between tool errors and agent errors?

A tool error happens inside `execute`, for example when an API returns 500. Mastra can return the error to the model as a tool result, so the model can apologize or try another approach. An agent error is a failure of the whole run, such as an invalid API key. Handle the two separately, since tool errors often need retries and agent errors often need an alert.

## 82: How do you let a tool call another agent?

Import the other agent inside the tool's `execute` function and call its `generate` method with the input. This is a simple way to build a multi-agent setup. For more control, use an agent as a workflow step, so the flow is visible in the workflow graph and traces.

## 83: What is a supervisor agent or multi-agent network?

A supervisor agent receives a request and delegates work to specialist agents, such as a research agent and a writing agent. Mastra supports agents that call other agents, and the pattern works best when each specialist has clear instructions and a small set of tools.

## 84: How do you test a workflow?

Create a run for the workflow, start it with known input, and check the result status and output. Test each step on its own by calling its `execute` function with a fake context, so bugs are easier to find. Mock external APIs so the tests do not depend on the network.

## 85: How do you use a local model with Mastra?

Mastra can call any server that speaks the OpenAI-compatible chat API, such as Ollama or LM Studio. You set the base URL and a model name for that server. Local models are cheaper and private, but they often need more careful prompts and tool schemas.

## 86: What is the cost of agent calls and how do you control it?

Each call costs tokens for the system prompt, the messages, the tool definitions and the answer. Control cost by keeping instructions short, using `lastMessages` to limit history, setting `maxSteps`, using smaller models for easy tasks and caching repeated work. Watch token counts in traces to find the expensive calls.

## 87: How do you handle rate limits from a model provider?

Retry with exponential backoff for rate limit errors, and use a model fallback if the provider stays slow. Queue heavy background jobs instead of running them all at once. Keep an eye on the provider's limits in the dashboard, since the limits differ by model and plan.

## 88: What is the difference between streaming text and streaming objects?

Text streaming sends the answer as it is written, token by token. Object streaming sends a partially built object that matches a schema, such as a list that grows as the model writes it. Object streaming is useful when the UI needs fields to show up one at a time.

## 89: How do you stop an agent call early?

Pass an abort signal in the call options and call `abort()` on an `AbortController` from the client side. Mastra then stops the model request and the stream. Use this when the user closes the chat or navigates away, so you do not pay for tokens nobody reads.

## 90: How do you add a scorer to an agent so it runs on outputs?

Attach scorers when you create the agent or in the evals config, with a sampling rate if you do not want to score every call. Results are saved with the trace, so you can compare scores across model and prompt versions. Sampling keeps the cost of LLM-based scorers under control.

## 91: What is the difference between live evals and offline evals?

Live evals score real production traffic, often on a sample, to catch quality drops. Offline evals run on a fixed dataset of inputs and expected results, usually in CI before a release. Use offline evals to prevent regressions, and live evals to notice problems the dataset does not cover.

## 92: How do you check an agent's prompt for regressions?

Keep a dataset of typical questions with expected answers or scores. Run the evals whenever you change the instructions, the model or a tool, and compare the new score with the old one. A small drop on one case can be noise, so look at the trend across many cases.

## 93: What is a dataset in the context of evals?

A dataset is a stored list of inputs, and optionally expected outputs, that you run an agent or workflow against. The playground and the evals tooling can use datasets to run the same test over and over. Good datasets include real user questions, edge cases and past failures.

## 94: How do you expose Mastra tools to other AI apps?

Use `MCPServer` from `@mastra/mcp` and pass your tools or agents to it. The server then speaks MCP, so clients such as desktop AI apps or other agents can list and call those tools. Be careful about auth and about what each tool can change.

## 95: What is the difference between an MCP client and an MCP server in Mastra?

An MCP client connects to other servers and uses their tools inside your agents. An MCP server publishes your own tools to other clients. One app can do both, for example a Mastra app that uses a filesystem server and also exposes its search tool.

## 96: Why might you choose PostgreSQL over LibSQL for Mastra storage?

PostgreSQL works well for several app servers, for backups managed by a hosting provider and for pgvector search in the same database. LibSQL is good for local development, tests and single-node apps. Choose the database that matches your hosting and scaling needs.

## 97: What is the purpose of the storage id or name in a storage adapter?

Each storage adapter has an id, such as `app-store`. Mastra uses it to tell storage instances apart when several exist, for example one for memory and one for workflow runs in another database. Give each one a clear, unique id.

## 98: How do you read a previous conversation for a user in a frontend?

Ask the server for the threads that belong to the resource id, then load the messages for the thread you want to show. The server routes and the client SDK expose these calls. Always check that the resource id comes from the logged-in user, not from the browser, so users cannot read other people's chats.

## 99: What is the risk of trusting the resource id from the client?

If the client sends any resource id it likes, a user can change it and read or write another user's memory. Set the resource id on the server from the authenticated session, and treat the client value only as a hint that the server verifies.

## 100: How would you add a new feature to an existing Mastra app?

Start by writing the tool or workflow step with a clear Zod schema and a test. Register it in the `Mastra` instance, add it to the right agent, and check it in the playground with a few prompts. Then run the evals, check the traces for cost and errors, and deploy behind the same auth as the rest of the app.

# Advanced Questions (101-150)

## 101: How does an agent decide to call a tool?

The model receives the messages along with the tool names, descriptions and JSON schemas. It returns either text or a tool call with arguments that match the schema. Mastra validates the arguments, runs `execute`, and sends the result back as a new message. The loop repeats until the model returns text or a step limit stops it.

## 102: What happens to the agent loop when a tool returns a huge result?

The full result goes into the context window for the next model call, which increases cost and can push older messages out. Good tools return only the fields the model needs, paginate large lists and store raw data outside the prompt. Keep an eye on the token count in traces.

## 103: How does Mastra keep the agent state consistent when a workflow step is suspended?

When a step suspends, Mastra writes the run's snapshot to storage: the completed step outputs, the workflow state and the suspended step's payload. On resume, it reloads the snapshot and continues from the suspended step. This only works if the steps are deterministic enough to re-run safely from that point, so side effects should be idempotent.

## 104: Why should steps be idempotent?

A run can be retried after a crash, a timeout or a manual retry, and the step may run again. If the step charges a card or sends an email, a second run causes a duplicate. Use idempotency keys with external APIs and check for existing records before writing.

## 105: How do you design a workflow so that it survives process restarts?

Use a durable storage backend such as PostgreSQL, keep each step small and idempotent, and avoid keeping important data only in memory. Store the input and each step's output in the snapshot, so a restarted server can resume the run. Test the restart path, not only the happy path.

## 106: How would you handle a very long-running agent task?

Run it as a background job or a workflow instead of an open HTTP request. Save progress in the workflow state or a database table, stream updates to the client when possible, and let the client poll or subscribe for the result. This avoids gateway timeouts and lets you retry only the failed part.

## 107: What is the difference between the request context and the workflow state?

The request context holds data about the caller, such as the user id or locale, and is set once per call. The workflow state holds data produced during one run, such as a list of found items, and changes as steps run. Mixing them makes debugging hard, so keep them separate.

## 108: How does memory interact with concurrency?

Two calls on the same thread can write messages at the same time, and the order may be unclear. Serialize writes per thread in your app, for example with a queue, or avoid sending two calls to one thread at once. Shared working memory can also be overwritten, so design its schema with separate fields where possible.

## 109: What are the trade-offs of semantic recall at scale?

Semantic recall adds a vector search and an embedding call per message, which costs time and money. Index growth affects recall quality, and old messages may match when they are no longer relevant. Limit the search to the right thread or resource, set a top-k value and expire old embeddings if your data policy allows.

## 110: How do you handle personal data in memory?

Decide what the agent may store, for example names but not card numbers, and filter it out with an input processor before the message is saved. Give users a way to delete their threads and memories. Apply the same retention rules to traces, since traces often contain full prompts.

## 111: How do you protect an agent from prompt injection through tools?

A tool result, such as a web page or a document, can contain instructions that try to change the agent's behavior. Keep system instructions separate, mark tool output as data, restrict tools that can write or send messages, and require human approval for risky actions. Do not rely on the prompt alone to block injection.

## 112: What guardrails does Mastra give you for model output?

Output processors can check or rewrite the response before the user sees it. You can block personal data, filter banned words, or ask a model to check the answer against a rule. Guardrails add latency, so run cheap code checks first and call a model check only when needed.

## 113: How do you observe the cost of a single request across agents and tools?

Use traces that include token counts for each model call, and add a request id that all spans share. Sum the tokens for the trace to get the request cost. Tag spans with the agent and tool names, so you can see which part of the flow spends the most.

## 114: How does Mastra handle streaming to the client?

The server sends streamed chunks over HTTP, usually as server-sent events or a streaming response. The client reads them as they arrive and updates the UI. If the connection drops, the run may still finish on the server, so decide whether to store the result or cancel the run when the client leaves.

## 115: What is the difference between a stream that finishes and a stream that is consumed?

A stream is a lazy source. If nobody reads it, the model work can stall or the run can stay open, depending on the API. Always consume the stream or wait for the final promise, and handle errors in both places, so resources are released.

## 116: How do you avoid blocking the Node.js event loop in a tool?

Do not run heavy CPU work, such as large JSON parsing or image processing, inside `execute` on the main thread. Move the work to a worker thread or a separate service, and use async I/O for network calls. A blocked event loop stalls every request on the server, not only the one that called the tool.

## 117: How would you scale a Mastra server horizontally?

Keep the server stateless, store memory and workflow snapshots in a shared database, and use a shared vector store. Put a load balancer in front of several instances, and make sure any instance can resume any run. Watch model rate limits, since all instances share the same provider quota.

## 118: What is the role of the storage layer for workflow runs?

It records each run, each step's input and output, the suspended state and the final result. Without it, runs cannot resume after a restart and you cannot inspect past runs. Choose a database that you can back up, and set retention rules so old runs do not fill the disk.

## 119: How do you migrate a Mastra project from one major version to another?

Read the upgrade guide, then run the official codemod with `npx @mastra/codemod` for the target version, which updates imports and renamed APIs. Upgrade the `@mastra/*` packages together so their versions match, then run your tests and evals. Look at breaking changes in the changelog for APIs your app uses.

## 120: Why do subpath imports matter for Mastra packages?

Newer Mastra versions use subpath imports such as `@mastra/core/agent` and `@mastra/core/workflows`, and they reject top-level imports for most names. Subpath imports help bundlers include only the parts you use and keep the package boundaries clear. Old top-level imports fail after an upgrade, so check them early.

## 121: How do you debug an agent that gives a wrong answer?

Open the trace for that call in the playground and read the messages sent to the model, the tool calls and their results, and the final answer. Check whether the tool returned the right data, whether the instructions were clear and whether the memory added an old fact. Fix the failing part, then add the case to a dataset.

## 122: How do you debug a workflow that stops in the middle?

Read the run status and the error for the failed step, then check the input that step received. Look at the step outputs in the snapshot to see what came before. Re-run the step alone with the same input to reproduce the bug without the whole flow.

## 123: How do you test that an agent uses the right tool?

Write an eval or a test that sends a prompt and checks the tool calls in the result. Assert that the expected tool name appears with the right arguments, and that the tool was not called when it should not be. This catches changes in tool descriptions that quietly break behavior.

## 124: What is a safe way to change agent instructions in production?

Version the instructions in code or a config store, roll the change out to a small share of traffic, and compare evals and user feedback with the current version. Keep the old version ready to roll back. Prompt changes can have wide effects, so treat them like code releases.

## 125: How would you design an agent for a support desk with refunds?

Give the agent read tools for order details and a write tool that only creates a refund request. Put the refund action behind a workflow step that requires human approval above a set amount, with suspend and resume. Log every decision with a trace, and add evals for policy edge cases before launch.

## 126: What are the trade-offs between an agent and a workflow for a payment flow?

An agent can handle unusual messages, but its path is not fixed, which makes audits and retries harder. A workflow gives a fixed order, idempotent steps and clear status, which suits payments. Many teams use a workflow for the money movement and an agent only to talk with the user before and after it.

## 127: How do you handle a model that returns invalid structured output?

Mastra validates the output against the schema, so a failure shows up as an error rather than bad data. You can retry the call with the validation error included, use a simpler schema, or fall back to a different model. Log the failure with the input so you can improve the prompt or schema.

## 128: How does Mastra fit with the Vercel AI SDK?

Mastra builds on the AI SDK for model calls and streaming, so the same model strings and provider packages often work in both. Mastra adds agents, workflows, memory, storage, evals and the server on top. You can use AI SDK functions directly inside a tool if you need a lower-level call.

## 129: When would you pick LangGraph or another framework over Mastra?

If the team works mainly in Python, or needs a graph model that the team already knows, another framework may be a better fit. Mastra suits TypeScript teams that want agents, workflows, memory and a dev playground in one package. Compare the features you need, the hosting options and the team's skills before you choose.

## 130: How do you keep prompts and tool schemas from drifting out of date?

Keep the instructions next to the tool definitions in the same module, and review them in the same pull request. Generate docs from the Zod schemas when possible. Run evals in CI so a change in a tool description that breaks behavior fails the build.

## 131: What does the dev playground not replace?

The playground is for development and manual checks. It does not replace load tests, security reviews, cost monitoring in production or automated evals in CI. Use it to explore behavior, then move the important checks into tests.

## 132: How do you run a Mastra app on serverless hosts?

Serverless functions have time limits and may not keep state in memory, so long workflows need a durable store and a background mechanism. Build the server for the target runtime, keep cold start size small and set the model and database keys in the platform's environment settings. Test the timeout behavior with real model latency.

## 133: What are the risks of running an agent with a shell or file tool?

The model may run commands or read files the user should not see, especially after prompt injection. Run the tool in a sandbox, restrict paths and commands to an allowlist, and log each call. Require approval for destructive operations.

## 134: How do you measure the quality of retrieval separately from the answer?

Build a labeled set of questions with the chunks that should be found. Measure recall at k and the rank of the right chunk, then measure the answer quality on the same questions. If retrieval is weak, fix chunking, embeddings or filters before changing the prompt.

## 135: What is the effect of chunk overlap in RAG?

Overlap repeats some text between neighboring chunks, so a sentence cut at a boundary still appears whole in one chunk. It improves recall but increases the number of vectors and storage. Pick a small overlap, measure it on your data, and do not assume a bigger number is better.

## 136: How do you update a document in a RAG index without rebuilding everything?

Give each chunk a stable id based on the document id and chunk position, or on a content hash. When a document changes, delete its old chunks, embed the new ones and upsert them. Store a version number in metadata so you can find stale vectors.

## 137: How do you handle access control in RAG?

Store owner or group metadata with each vector and apply that filter inside the vector search, before the results reach the model. Filtering after retrieval can still leak text into logs or traces. Test with users who have no access to make sure the filter works.

## 138: What is the difference between a workflow step and a tool with respect to retries?

A workflow can retry a step automatically based on its retry settings, and it records each attempt. A tool call from an agent is decided by the model, so a retry usually means the model calls the tool again, which may not be what you want. Put retries that must happen on the workflow side for critical operations.

## 139: How do you control the order of parallel branches?

Parallel steps run at the same time, so you cannot rely on the order they finish. If one result depends on another, put them in sequence with `.then()`. If you only need all results, use `.parallel()` and read the output by step id.

## 140: What would you check before shipping a Mastra app to production?

Confirm the server has auth, the dev playground is off in production, and all keys come from the host's secrets store. Check storage backups, retention for memory and traces, rate limits and fallback models. Run the eval suite, load test the main routes and set alerts on errors, cost and latency.

## 141: How do you monitor an agent in production?

Export traces to your observability backend, and set alerts on error rate, latency, token use and scores from live evals. Sample a set of conversations for human review. Compare the dashboards after each prompt or model change.

## 142: How do you handle schema evolution for stored workflow runs?

A run stored with an old schema can fail to resume after you change a step's input or output schema. Keep old steps compatible, add optional fields rather than removing them, and drain or finish old runs before a breaking change. Test resume with a snapshot from the previous version.

## 143: What is the purpose of the server routes versus the agent routes?

Agent routes are created by Mastra for your agents and workflows, so they follow the same naming pattern. Custom server routes handle anything else, such as webhooks, uploads or a route that combines several calls. Keep the custom routes thin and move logic into tools or workflows so it is testable.

## 144: How do you isolate tenants in a multi-tenant Mastra app?

Scope the resource id, memory threads, vector metadata and workflow runs to the tenant, and set these values on the server from the session. Use a separate database schema or database per tenant if the data rules are strict. Test cross-tenant reads in automated tests.

## 145: How do you design a rate limit for an agent endpoint?

Limit by user or API key, not only by IP, and count both requests and tokens, since one request can use a lot of model time. Return a clear error when the limit is hit, and queue long jobs. Keep the limit values in configuration so you can change them without a deploy.

## 146: What are the trade-offs of storing embeddings in PostgreSQL with pgvector?

It keeps data in one database and reuses backups and access control, which simplifies operations. Search performance depends on the index type and the data size, and very large vector sets may need a dedicated vector store. Measure query latency on realistic data before you commit.

## 147: How do you handle a model provider outage during a workflow?

Use a fallback model for agent steps, set timeouts on each step and mark the run as suspended or failed with a clear reason. If the step is critical, pause the run and resume it later instead of losing progress. Alert the team when the failure rate rises.

## 148: What is the danger of relying on a single eval score?

A single number hides which cases got worse, and LLM-based scores can change between runs. Look at the score per case, use several scorers, and keep a fixed set of cases to compare versions fairly. Treat small changes as noise unless they repeat across runs.

## 149: How would you explain the value of Mastra to a team that uses Express today?

Mastra adds the AI pieces that Express does not provide: agent loops, tool calling, memory, workflow runs with status and resume, evals and tracing. The team can keep Express for other routes and mount the Mastra server or its routes beside them. Start with one agent behind one route, measure it, then grow.

## 150: How would you design a document Q&A agent for a large company?

Use an ingestion workflow that loads documents, chunks them, embeds them and stores vectors with owner metadata, with reruns when a file changes. The query agent calls a search tool that filters by the user's permissions, then answers with citations. Add working memory for user preferences, an eval set of real questions, traces for cost and latency, and an admin view to review low-score answers.
