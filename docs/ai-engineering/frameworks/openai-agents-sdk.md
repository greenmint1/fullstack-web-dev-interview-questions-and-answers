# OpenAI Agents SDK Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about the OpenAI Agents SDK: 50 easy, 50 moderate and 50 advanced. The answers target the JavaScript and TypeScript SDK (`@openai/agents` 0.23.x), with notes on the Python SDK (`openai-agents`) where it differs. The SDK changes often, so check the official docs before you rely on a detail.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the OpenAI Agents SDK?](#1-what-is-the-openai-agents-sdk)
- [2: How do you install the JavaScript SDK?](#2-how-do-you-install-the-javascript-sdk)
- [3: How do you install the Python SDK?](#3-how-do-you-install-the-python-sdk)
- [4: What is an agent in this SDK?](#4-what-is-an-agent-in-this-sdk)
- [5: How do you create a basic agent in JavaScript?](#5-how-do-you-create-a-basic-agent-in-javascript)
- [6: How do you run an agent and read the answer?](#6-how-do-you-run-an-agent-and-read-the-answer)
- [7: What does the run loop do?](#7-what-does-the-run-loop-do)
- [8: What is a tool?](#8-what-is-a-tool)
- [9: How do you define a tool in JavaScript?](#9-how-do-you-define-a-tool-in-javascript)
- [10: How do you define a tool in Python?](#10-how-do-you-define-a-tool-in-python)
- [11: What is the purpose of the instructions field?](#11-what-is-the-purpose-of-the-instructions-field)
- [12: What does the model field do?](#12-what-does-the-model-field-do)
- [13: What is modelSettings used for?](#13-what-is-modelsettings-used-for)
- [14: What is the difference between finalOutput and the full result?](#14-what-is-the-difference-between-finaloutput-and-the-full-result)
- [15: What is outputType?](#15-what-is-outputtype)
- [16: How do you get structured output in JavaScript?](#16-how-do-you-get-structured-output-in-javascript)
- [17: What is the maxTurns option?](#17-what-is-the-maxturns-option)
- [18: What is a handoff?](#18-what-is-a-handoff)
- [19: How do you set up a simple handoff in JavaScript?](#19-how-do-you-set-up-a-simple-handoff-in-javascript)
- [20: What is a guardrail?](#20-what-is-a-guardrail)
- [21: What is a session?](#21-what-is-a-session)
- [22: What is tracing?](#22-what-is-tracing)
- [23: How do you turn off tracing?](#23-how-do-you-turn-off-tracing)
- [24: What is streaming?](#24-what-is-streaming)
- [25: How do you stream text in JavaScript?](#25-how-do-you-stream-text-in-javascript)
- [26: What are the three kinds of events you get when streaming?](#26-what-are-the-three-kinds-of-events-you-get-when-streaming)
- [27: What is the Runner class?](#27-what-is-the-runner-class)
- [28: What is the run context?](#28-what-is-the-run-context)
- [29: How does a tool read the run context?](#29-how-does-a-tool-read-the-run-context)
- [30: How do you give an agent dynamic instructions?](#30-how-do-you-give-an-agent-dynamic-instructions)
- [31: What are hosted tools?](#31-what-are-hosted-tools)
- [32: How do you search your own files with fileSearchTool?](#32-how-do-you-search-your-own-files-with-filesearchtool)
- [33: What is the difference between a function tool and a hosted tool?](#33-what-is-the-difference-between-a-function-tool-and-a-hosted-tool)
- [34: How do you use an agent as a tool?](#34-how-do-you-use-an-agent-as-a-tool)
- [35: When should you use a handoff and when an agent as a tool?](#35-when-should-you-use-a-handoff-and-when-an-agent-as-a-tool)
- [36: What does handoffDescription do?](#36-what-does-handoffdescription-do)
- [37: What is the name of the tool the model calls for a handoff?](#37-what-is-the-name-of-the-tool-the-model-calls-for-a-handoff)
- [38: How do you know which agent produced the final answer?](#38-how-do-you-know-which-agent-produced-the-final-answer)
- [39: How do you continue a conversation across turns without a session?](#39-how-do-you-continue-a-conversation-across-turns-without-a-session)
- [40: How do you use a session to keep history automatically?](#40-how-do-you-use-a-session-to-keep-history-automatically)
- [41: What is OpenAIConversationsSession?](#41-what-is-openaiconversationssession)
- [42: What is the Python equivalent of sessions?](#42-what-is-the-python-equivalent-of-sessions)
- [43: How do you write an input guardrail?](#43-how-do-you-write-an-input-guardrail)
- [44: What is an output guardrail?](#44-what-is-an-output-guardrail)
- [45: Which agent's guardrails run?](#45-which-agents-guardrails-run)
- [46: What is the default model and how do you change it?](#46-what-is-the-default-model-and-how-do-you-change-it)
- [47: How do you set the API key in code instead of an environment variable?](#47-how-do-you-set-the-api-key-in-code-instead-of-an-environment-variable)
- [48: What errors can run() throw?](#48-what-errors-can-run-throw)
- [49: What happens when a tool throws an error?](#49-what-happens-when-a-tool-throws-an-error)
- [50: Does the SDK work with models from other providers?](#50-does-the-sdk-work-with-models-from-other-providers)

### Moderate Questions (51-100)

- [51: How do you build a triage agent that routes to specialists?](#51-how-do-you-build-a-triage-agent-that-routes-to-specialists)
- [52: Why use Agent.create instead of new Agent for handoffs?](#52-why-use-agentcreate-instead-of-new-agent-for-handoffs)
- [53: How do you customize a handoff with the handoff() helper?](#53-how-do-you-customize-a-handoff-with-the-handoff-helper)
- [54: What is a handoff input filter?](#54-what-is-a-handoff-input-filter)
- [55: What is RECOMMENDED_PROMPT_PREFIX?](#55-what-is-recommended_prompt_prefix)
- [56: How do you return structured output and use it in code?](#56-how-do-you-return-structured-output-and-use-it-in-code)
- [57: What is toolUseBehavior?](#57-what-is-toolusebehavior)
- [58: How do you force the model to call a tool?](#58-how-do-you-force-the-model-to-call-a-tool)
- [59: Which modelSettings are commonly used?](#59-which-modelsettings-are-commonly-used)
- [60: How do you connect to a local MCP server over stdio?](#60-how-do-you-connect-to-a-local-mcp-server-over-stdio)
- [61: How do you connect to a remote MCP server?](#61-how-do-you-connect-to-a-remote-mcp-server)
- [62: How do you limit which MCP tools an agent can use?](#62-how-do-you-limit-which-mcp-tools-an-agent-can-use)
- [63: What does cacheToolsList do on an MCP server?](#63-what-does-cachetoolslist-do-on-an-mcp-server)
- [64: How do you require approval before a tool runs?](#64-how-do-you-require-approval-before-a-tool-runs)
- [65: How do you pause a run for approval and resume it later, in another process?](#65-how-do-you-pause-a-run-for-approval-and-resume-it-later-in-another-process)
- [66: How do you decide approval per call?](#66-how-do-you-decide-approval-per-call)
- [67: How do you stream a run that has a handoff and tool calls to a UI?](#67-how-do-you-stream-a-run-that-has-a-handoff-and-tool-calls-to-a-ui)
- [68: How do you pipe streamed text to a Node.js HTTP response?](#68-how-do-you-pipe-streamed-text-to-a-nodejs-http-response)
- [69: How do you cancel a run?](#69-how-do-you-cancel-a-run)
- [70: What is in a trace and where can you see it?](#70-what-is-in-a-trace-and-where-can-you-see-it)
- [71: How do you group several runs into one trace?](#71-how-do-you-group-several-runs-into-one-trace)
- [72: How do you link traces from the same conversation?](#72-how-do-you-link-traces-from-the-same-conversation)
- [73: How do you send traces to another observability tool?](#73-how-do-you-send-traces-to-another-observability-tool)
- [74: How do you keep sensitive data out of traces?](#74-how-do-you-keep-sensitive-data-out-of-traces)
- [75: How do you add a custom span?](#75-how-do-you-add-a-custom-span)
- [76: What are lifecycle hooks?](#76-what-are-lifecycle-hooks)
- [77: How do you read token usage for a run?](#77-how-do-you-read-token-usage-for-a-run)
- [78: How do you return a fallback answer when maxTurns is exceeded?](#78-how-do-you-return-a-fallback-answer-when-maxturns-is-exceeded)
- [79: How do tool timeouts work?](#79-how-do-tool-timeouts-work)
- [80: How do you hide a tool for some users?](#80-how-do-you-hide-a-tool-for-some-users)
- [81: What are tool guardrails?](#81-what-are-tool-guardrails)
- [82: Do guardrails run before or at the same time as the agent?](#82-do-guardrails-run-before-or-at-the-same-time-as-the-agent)
- [83: How do you use a model as a guardrail?](#83-how-do-you-use-a-model-as-a-guardrail)
- [84: How do you run agents in parallel?](#84-how-do-you-run-agents-in-parallel)
- [85: What is the difference between orchestrating with the LLM and with code?](#85-what-is-the-difference-between-orchestrating-with-the-llm-and-with-code)
- [86: How do you chain agents with structured outputs?](#86-how-do-you-chain-agents-with-structured-outputs)
- [87: How do you use stored prompts from the OpenAI dashboard?](#87-how-do-you-use-stored-prompts-from-the-openai-dashboard)
- [88: How do you reuse an agent with small changes?](#88-how-do-you-reuse-an-agent-with-small-changes)
- [89: How do you use previousResponseId to save tokens?](#89-how-do-you-use-previousresponseid-to-save-tokens)
- [90: How do you switch to the Chat Completions API?](#90-how-do-you-switch-to-the-chat-completions-api)
- [91: How do you test an agent without calling the API?](#91-how-do-you-test-an-agent-without-calling-the-api)
- [92: How do you validate that tools get the right arguments?](#92-how-do-you-validate-that-tools-get-the-right-arguments)
- [93: What is the difference between finalOutput, newItems and history?](#93-what-is-the-difference-between-finaloutput-newitems-and-history)
- [94: How do you build a realtime voice agent?](#94-how-do-you-build-a-realtime-voice-agent)
- [95: Why do browser voice agents use ephemeral keys?](#95-why-do-browser-voice-agents-use-ephemeral-keys)
- [96: What can realtime agents do?](#96-what-can-realtime-agents-do)
- [97: How does the Python SDK define tools?](#97-how-does-the-python-sdk-define-tools)
- [98: How does the Python SDK handle context?](#98-how-does-the-python-sdk-handle-context)
- [99: What is the Python voice pipeline?](#99-what-is-the-python-voice-pipeline)
- [100: How do you choose between the JavaScript and Python SDKs?](#100-how-do-you-choose-between-the-javascript-and-python-sdks)

### Advanced Questions (101-150)

- [101: Walk through what happens inside one call to run().](#101-walk-through-what-happens-inside-one-call-to-run)
- [102: How does the SDK decide that a run is finished?](#102-how-does-the-sdk-decide-that-a-run-is-finished)
- [103: Why is the run context not sent to the model, and why does that matter for security?](#103-why-is-the-run-context-not-sent-to-the-model-and-why-does-that-matter-for-security)
- [104: How would you defend an agent against prompt injection from tool results?](#104-how-would-you-defend-an-agent-against-prompt-injection-from-tool-results)
- [105: How does human-in-the-loop work under the hood?](#105-how-does-human-in-the-loop-work-under-the-hood)
- [106: What do you need to watch for when storing RunState?](#106-what-do-you-need-to-watch-for-when-storing-runstate)
- [107: How would you design a multi-agent customer support system?](#107-how-would-you-design-a-multi-agent-customer-support-system)
- [108: When does a multi-agent setup make things worse?](#108-when-does-a-multi-agent-setup-make-things-worse)
- [109: How do you prevent handoff loops?](#109-how-do-you-prevent-handoff-loops)
- [110: How do you control which model calls see which data?](#110-how-do-you-control-which-model-calls-see-which-data)
- [111: How do you manage long conversations that outgrow the context window?](#111-how-do-you-manage-long-conversations-that-outgrow-the-context-window)
- [112: What is the trade-off between sessions, previousResponseId and sending full history?](#112-what-is-the-trade-off-between-sessions-previousresponseid-and-sending-full-history)
- [113: How do you run tools in parallel safely?](#113-how-do-you-run-tools-in-parallel-safely)
- [114: How do you add retries for model calls?](#114-how-do-you-add-retries-for-model-calls)
- [115: How do you handle rate limits when many users run agents at once?](#115-how-do-you-handle-rate-limits-when-many-users-run-agents-at-once)
- [116: How do you write a custom model provider?](#116-how-do-you-write-a-custom-model-provider)
- [117: What breaks when you use a non-OpenAI model?](#117-what-breaks-when-you-use-a-non-openai-model)
- [118: How does tracing affect performance and how do you tune it?](#118-how-does-tracing-affect-performance-and-how-do-you-tune-it)
- [119: What do you need to know about running the SDK on serverless or edge runtimes?](#119-what-do-you-need-to-know-about-running-the-sdk-on-serverless-or-edge-runtimes)
- [120: How would you evaluate an agent?](#120-how-would-you-evaluate-an-agent)
- [121: How do you design good tool descriptions and schemas?](#121-how-do-you-design-good-tool-descriptions-and-schemas)
- [122: How do you return large data from a tool without blowing up the context?](#122-how-do-you-return-large-data-from-a-tool-without-blowing-up-the-context)
- [123: How do you make tools idempotent and why does it matter?](#123-how-do-you-make-tools-idempotent-and-why-does-it-matter)
- [124: How do you give different users different tools in the same app?](#124-how-do-you-give-different-users-different-tools-in-the-same-app)
- [125: How do you stream structured output?](#125-how-do-you-stream-structured-output)
- [126: How do you surface tool approvals in a streaming UI?](#126-how-do-you-surface-tool-approvals-in-a-streaming-ui)
- [127: How would you build a coding agent with this SDK?](#127-how-would-you-build-a-coding-agent-with-this-sdk)
- [128: What is the computer use tool and what are its risks?](#128-what-is-the-computer-use-tool-and-what-are-its-risks)
- [129: How do you connect many MCP servers reliably?](#129-how-do-you-connect-many-mcp-servers-reliably)
- [130: How do you secure MCP servers used by an agent?](#130-how-do-you-secure-mcp-servers-used-by-an-agent)
- [131: How does the SDK handle model refusals?](#131-how-does-the-sdk-handle-model-refusals)
- [132: How do you design an agent that must always produce valid JSON for a downstream system?](#132-how-do-you-design-an-agent-that-must-always-produce-valid-json-for-a-downstream-system)
- [133: How would you implement a planner and executor pattern?](#133-how-would-you-implement-a-planner-and-executor-pattern)
- [134: How do you share state between agents in one run?](#134-how-do-you-share-state-between-agents-in-one-run)
- [135: How do you track cost per user or per feature?](#135-how-do-you-track-cost-per-user-or-per-feature)
- [136: What are the most common production failures with agents and how do you catch them?](#136-what-are-the-most-common-production-failures-with-agents-and-how-do-you-catch-them)
- [137: How do you migrate from the Assistants API to the Agents SDK?](#137-how-do-you-migrate-from-the-assistants-api-to-the-agents-sdk)
- [138: How does the SDK relate to the Responses API?](#138-how-does-the-sdk-relate-to-the-responses-api)
- [139: How does the SDK compare with LangGraph?](#139-how-does-the-sdk-compare-with-langgraph)
- [140: How would you run long tasks that take hours?](#140-how-would-you-run-long-tasks-that-take-hours)
- [141: How do you keep agent behavior stable when you upgrade the model?](#141-how-do-you-keep-agent-behavior-stable-when-you-upgrade-the-model)
- [142: How do you handle personal data in an agent system?](#142-how-do-you-handle-personal-data-in-an-agent-system)
- [143: What is the role of reasoning models in agent loops?](#143-what-is-the-role-of-reasoning-models-in-agent-loops)
- [144: How do you debug an agent that calls the wrong tool?](#144-how-do-you-debug-an-agent-that-calls-the-wrong-tool)
- [145: How do you build a research agent that cites sources?](#145-how-do-you-build-a-research-agent-that-cites-sources)
- [146: How would you deploy a voice support agent?](#146-how-would-you-deploy-a-voice-support-agent)
- [147: What are the limits of guardrails?](#147-what-are-the-limits-of-guardrails)
- [148: How do you unit test guardrails and tools?](#148-how-do-you-unit-test-guardrails-and-tools)
- [149: How do you structure a large agent codebase?](#149-how-do-you-structure-a-large-agent-codebase)
- [150: Describe how you would take an Agents SDK prototype to production.](#150-describe-how-you-would-take-an-agents-sdk-prototype-to-production)

---

# Easy Questions (1-50)

## 1: What is the OpenAI Agents SDK?

It is an open source toolkit from OpenAI for building apps where a language model runs a loop: it reads instructions, calls tools, hands work to other agents, and stops when it has a final answer. The JavaScript and TypeScript package is `@openai/agents`, and the Python package is `openai-agents`. The SDK handles the model loop, tool calls, handoffs, guardrails, sessions, tracing, and streaming so you do not have to write that plumbing yourself.

## 2: How do you install the JavaScript SDK?

Install the package with npm, pnpm, or yarn. The SDK reads the API key from the `OPENAI_API_KEY` environment variable by default.

```bash
npm install @openai/agents zod
export OPENAI_API_KEY="your-key-here"
```

Zod is listed here because the `tool()` helper uses Zod schemas for tool parameters.

## 3: How do you install the Python SDK?

Install the `openai-agents` package with pip or uv. The Python package is imported as `agents`.

```bash
pip install openai-agents
```

```python
from agents import Agent, Runner

agent = Agent(name="Assistant", instructions="You are a helpful assistant.")
result = Runner.run_sync(agent, "Say hello in French.")
print(result.final_output)
```

## 4: What is an agent in this SDK?

An agent is a configured model with a name, instructions (the system prompt), and optional tools, handoffs, guardrails, and output type. It does not run by itself. You pass it to `run()` or `Runner.run()` along with user input to start a run.

## 5: How do you create a basic agent in JavaScript?

Import `Agent` from the package and pass a config object. The `name` helps with tracing and handoffs, and `instructions` tells the model how to behave.

```javascript
import { Agent } from "@openai/agents";

const agent = new Agent({
  name: "Support Bot",
  instructions: "Answer questions about our product in two short sentences.",
  model: "gpt-4.1-mini",
});
```

## 6: How do you run an agent and read the answer?

Call `run(agent, input)` with the agent and a string. The function returns a promise. The text the model produced is on `result.finalOutput`.

```javascript
import { Agent, run } from "@openai/agents";

const agent = new Agent({
  name: "Greeter",
  instructions: "Reply politely in one sentence.",
});

const result = await run(agent, "Hi there");
console.log(result.finalOutput);
```

## 7: What does the run loop do?

The runner sends the input and instructions to the model. If the model asks to call a tool, the SDK runs that tool, adds the result to the conversation, and calls the model again. It repeats this until the model returns a final output, a handoff ends the turn, or the run hits its turn limit. The run ends with a result object that holds the final output and all items produced.

## 8: What is a tool?

A tool is a function the model can choose to call. Each tool has a name, a description the model reads, a parameter schema, and an `execute` function that does the work. Tools let an agent fetch data, call APIs, or change state. The model only sees the name, description, and schema. It never sees your code.

## 9: How do you define a tool in JavaScript?

Use the `tool()` helper. Describe the parameters with a Zod schema, and the SDK turns it into the JSON schema the model needs. The `execute` function receives the parsed arguments.

```javascript
import { Agent, tool } from "@openai/agents";
import { z } from "zod";

const getWeather = tool({
  name: "get_weather",
  description: "Get the current weather for a city.",
  parameters: z.object({
    city: z.string().describe("The city name"),
  }),
  execute: async ({ city }) => {
    return `It is 18 degrees and cloudy in ${city}.`;
  },
});

const agent = new Agent({
  name: "Weather Agent",
  instructions: "Use the weather tool when the user asks about weather.",
  tools: [getWeather],
});
```

## 10: How do you define a tool in Python?

Decorate a normal function with `@function_tool`. The SDK reads the type hints and the docstring to build the schema.

```python
from agents import Agent, function_tool

@function_tool
def get_weather(city: str) -> str:
    """Get the current weather for a city."""
    return f"It is 18 degrees and cloudy in {city}."

agent = Agent(
    name="Weather Agent",
    instructions="Use the weather tool when the user asks about weather.",
    tools=[get_weather],
)
```

## 11: What is the purpose of the instructions field?

Instructions set the role, rules, and style for the agent. They are sent to the model on every turn of the run. Good instructions name the job, the tools to use and when, and the format of the answer. The field can also be a function that builds the text at run time from the run context.

## 12: What does the model field do?

It selects the model the agent calls, such as a GPT model id. You can pass a string or a custom Model object. Each agent in a multi-agent system can use a different model. A cheaper model can handle simple triage while a stronger model handles hard reasoning.

## 13: What is modelSettings used for?

`modelSettings` holds tuning values sent to the model with each request, such as `temperature`, `topP`, `toolChoice`, and `reasoning` effort for reasoning models. Set these on the agent to make its behavior more predictable or to control cost.

## 14: What is the difference between finalOutput and the full result?

`finalOutput` is the value the agent returned at the end of the run, usually a string. The full result also includes `newItems` (messages, tool calls, tool outputs, and handoffs created during the run), `history` (the full input list for the next turn), `lastAgent` (the agent that produced the final output), and `rawResponses` (the raw model responses).

## 15: What is outputType?

`outputType` tells the agent what shape its final answer must have. You can give a Zod schema in JavaScript or a Pydantic model or dataclass in Python. The SDK asks the model for structured output that matches that schema and parses the result. With a schema, `finalOutput` is a typed object instead of a string.

## 16: How do you get structured output in JavaScript?

Pass a Zod schema as `outputType`. The final output is then an object that matches the schema.

```javascript
import { Agent, run } from "@openai/agents";
import { z } from "zod";

const extractor = new Agent({
  name: "Extractor",
  instructions: "Extract the person name and age from the text.",
  outputType: z.object({
    name: z.string(),
    age: z.number(),
  }),
});

const result = await run(extractor, "Maria is 34 years old.");
console.log(result.finalOutput.name, result.finalOutput.age);
```

## 17: What is the maxTurns option?

`maxTurns` limits how many model calls a single run can make. It protects you from loops where the model keeps calling tools without finishing. If the limit is reached, the SDK throws a `MaxTurnsExceededError`. The default is 10 turns in the JavaScript SDK. You can pass a different number in the run options.

```javascript
const result = await run(agent, "Plan my trip", { maxTurns: 5 });
```

## 18: What is a handoff?

A handoff lets one agent pass control of the conversation to another agent. The first agent is the triage or router agent, and the second is the specialist. The receiving agent takes over the run and answers the user. Handoffs are modeled as a special tool that the model can call, so the decision is made by the model.

## 19: How do you set up a simple handoff in JavaScript?

Create the specialist agent first. Then list it in the `handoffs` array of the triage agent. Give each agent a clear `handoffDescription` so the model knows when to choose it.

```javascript
import { Agent, run } from "@openai/agents";

const billing = new Agent({
  name: "Billing",
  handoffDescription: "Handles invoices, refunds, and payment questions.",
  instructions: "Answer billing questions clearly.",
});

const triage = new Agent({
  name: "Triage",
  instructions:
    "Send billing questions to the billing agent. Answer others yourself.",
  handoffs: [billing],
});

const result = await run(triage, "I was charged twice this month.");
console.log(result.lastAgent?.name);
```

## 20: What is a guardrail?

A guardrail is a check that runs next to the agent and can stop a run. Input guardrails check the user input before or while the agent runs. Output guardrails check the final answer before it goes back to the caller. A guardrail returns a result that says whether its tripwire was triggered. When a tripwire fires, the run throws an error instead of returning the answer.

## 21: What is a session?

A session stores conversation history between runs so you do not have to pass the full history yourself. You pass a session object to `run()`, and the SDK loads the earlier items, adds the new input, and saves the new items after the run. The SDK includes an in memory session class, and you can write your own storage.

```javascript
import { Agent, MemorySession, run } from "@openai/agents";

const agent = new Agent({ name: "Chat", instructions: "Be brief." });
const session = new MemorySession();

await run(agent, "My name is Ana.", { session });
const reply = await run(agent, "What is my name?", { session });
console.log(reply.finalOutput);
```

## 22: What is tracing?

Tracing records what happened during a run as a tree of spans. A trace covers one full run, and spans inside it cover agent turns, model calls, tool calls, guardrails, and handoffs. The SDK sends traces to the OpenAI dashboard by default. You can turn tracing off, add your own processors, or add custom spans for your own code.

## 23: How do you turn off tracing?

Set the `OPENAI_AGENTS_DISABLE_TRACING` environment variable to `1` or `true`. In JavaScript you can also call `setTracingDisabled(true)`. You might do this for tests, or for workloads that must not send data to an external dashboard.

## 24: What is streaming?

Streaming sends the model output and run events as they happen, instead of waiting for the whole run to finish. In JavaScript you pass `{ stream: true }` to `run()`. The returned object is async iterable and emits events such as text deltas and tool calls. Streaming is useful for chat interfaces where the user should see text appear quickly.

## 25: How do you stream text in JavaScript?

Pass `stream: true`, loop over the result with `for await`, and read the text delta events. Wait for `result.completed` before reading the final state.

```javascript
import { Agent, run } from "@openai/agents";

const agent = new Agent({ name: "Poet", instructions: "Write short poems." });
const stream = await run(agent, "Write a poem about rain.", { stream: true });

const textStream = stream.toTextStream();
for await (const chunk of textStream) {
  process.stdout.write(chunk);
}
await stream.completed;
```

## 26: What are the three kinds of events you get when streaming?

`raw_model_stream_event` carries the raw events from the model, such as text deltas. `run_item_stream_event` fires when a full item is created, for example a tool call, a tool result or a message. `agent_updated_stream_event` fires when a handoff makes a different agent the current one. Use raw events for live text, and item events for progress updates such as "searching the web".

## 27: What is the Runner class?

`run()` is a shortcut that uses a default `Runner`. Create your own `Runner` when you want shared settings for many runs, such as a default model, a workflow name for traces, or run-level guardrails.

```javascript
import { Runner } from "@openai/agents";

const runner = new Runner({ model: "gpt-5-mini", workflowName: "Support bot" });
const result = await runner.run(agent, "Hi there");
```

## 28: What is the run context?

The context is an object you pass to `run()` with your own data, such as the current user or a database client. Tools, guardrails and dynamic instructions can read it. It is never sent to the model, so it is a safe place for IDs and connections.

```javascript
const result = await run(agent, "What is my plan?", {
  context: { userId: "u_123" },
});
```

## 29: How does a tool read the run context?

The `execute` function gets the parsed arguments first and the `RunContext` second. Your data sits on `runContext.context`.

```javascript
import { tool } from "@openai/agents";
import { z } from "zod";

const getPlan = tool({
  name: "get_plan",
  description: "Get the subscription plan of the current user.",
  parameters: z.object({}),
  execute: async (_args, runContext) => {
    const { userId } = runContext.context;
    return `User ${userId} is on the Pro plan.`;
  },
});
```

## 30: How do you give an agent dynamic instructions?

Pass a function instead of a string. It receives the run context and the agent, and can return a string or a promise of one. This lets you add the user's name, today's date or feature flags at run time.

```javascript
const agent = new Agent({
  name: "Helper",
  instructions: (runContext) =>
    `You are helping ${runContext.context.userName}. Today is ${new Date().toDateString()}.`,
});
```

## 31: What are hosted tools?

Hosted tools run on OpenAI's servers instead of in your code. Examples are `webSearchTool()`, `fileSearchTool()`, `codeInterpreterTool()`, `imageGenerationTool()` and `hostedMcpTool()`. You add them to `tools` like any other tool. They need the Responses API, which is the SDK's default for OpenAI models.

```javascript
import { Agent, webSearchTool } from "@openai/agents";

const researcher = new Agent({
  name: "Researcher",
  instructions: "Search the web and cite sources.",
  tools: [webSearchTool()],
});
```

## 32: How do you search your own files with fileSearchTool?

Upload files to an OpenAI vector store, then pass its ID to `fileSearchTool`. The model decides when to search and gets the matching chunks back.

```javascript
import { fileSearchTool } from "@openai/agents";

const docsAgent = new Agent({
  name: "Docs",
  instructions: "Answer using the company handbook.",
  tools: [fileSearchTool(["vs_abc123"])],
});
```

## 33: What is the difference between a function tool and a hosted tool?

A function tool is your own code that runs in your process, so you control what it does and what data it touches. A hosted tool runs on OpenAI's side, so you don't write or host it, but you can only configure it with the options it offers. You can mix both kinds on one agent.

## 34: How do you use an agent as a tool?

Call `agent.asTool()`. The main agent calls the other agent like a function, gets its final output back, and keeps control of the conversation. This is different from a handoff, where the other agent takes over.

```javascript
const translator = new Agent({
  name: "Translator",
  instructions: "Translate to Spanish.",
});

const main = new Agent({
  name: "Main",
  instructions: "Use the translator tool when asked to translate.",
  tools: [
    translator.asTool({
      toolName: "translate_to_spanish",
      toolDescription: "Translate text to Spanish.",
    }),
  ],
});
```

## 35: When should you use a handoff and when an agent as a tool?

Use a handoff when another agent should take over the conversation, for example routing a customer to a billing specialist. Use an agent as a tool when a main agent needs a sub-result, such as a translation or a summary, and should keep talking to the user itself. Tools keep one agent in charge, and handoffs pass control.

## 36: What does handoffDescription do?

`handoffDescription` is a short text on an agent that explains when other agents should hand off to it. The SDK uses it in the handoff tool description that the routing agent sees. Clear descriptions make routing much more accurate.

```javascript
const billing = new Agent({
  name: "Billing agent",
  handoffDescription: "Handles invoices, refunds and payment problems.",
  instructions: "Help with billing questions.",
});
```

## 37: What is the name of the tool the model calls for a handoff?

Each handoff becomes a tool named like `transfer_to_<agent_name>`, with the name turned into a safe identifier. You can change the name and description with the `handoff()` helper using `toolNameOverride` and `toolDescriptionOverride`.

## 38: How do you know which agent produced the final answer?

`result.lastAgent` is the agent that was active when the run ended. After a handoff, it is the agent that received the handoff. You can pass `lastAgent` as the starting agent of the next turn, so the user keeps talking to the specialist.

## 39: How do you continue a conversation across turns without a session?

Take `result.history`, which holds the input plus everything generated, add the next user message, and pass the whole list to the next `run()`.

```javascript
import { run, user } from "@openai/agents";

let result = await run(agent, "My name is Ana.");
result = await run(agent, [...result.history, user("What is my name?")]);
console.log(result.finalOutput);
```

## 40: How do you use a session to keep history automatically?

Pass a session object to `run()`. The SDK loads earlier items before the run and saves new ones after. `MemorySession` keeps history in memory, which is good for tests and demos.

```javascript
import { Agent, run, MemorySession } from "@openai/agents";

const session = new MemorySession();
await run(agent, "I live in Berlin.", { session });
const result = await run(agent, "What city do I live in?", { session });
console.log(result.finalOutput);
```

## 41: What is OpenAIConversationsSession?

It is a session that stores history in the OpenAI Conversations API instead of your own database. History survives restarts without you running storage, but the data lives on OpenAI's side and you depend on that API. Use your own store if you need full control over retention.

## 42: What is the Python equivalent of sessions?

Python ships `SQLiteSession`, plus other backends such as a Redis session and an SQLAlchemy session. You pass `session=` to `Runner.run`.

```python
from agents import Agent, Runner, SQLiteSession

agent = Agent(name="Assistant", instructions="Be brief.")
session = SQLiteSession("user_123", "chats.db")
await Runner.run(agent, "I like tea.", session=session)
result = await Runner.run(agent, "What do I like?", session=session)
```

## 43: How do you write an input guardrail?

An input guardrail is an object with a name and an `execute` function. It returns `tripwireTriggered: true` to block the run. When it trips, `run()` throws `InputGuardrailTripwireTriggered`.

```javascript
import { Agent, run, InputGuardrailTripwireTriggered } from "@openai/agents";

const noHomework = {
  name: "No homework",
  execute: async ({ input }) => {
    const text = typeof input === "string" ? input : JSON.stringify(input);
    return { outputInfo: null, tripwireTriggered: /homework/i.test(text) };
  },
};

const agent = new Agent({
  name: "Tutor",
  instructions: "Help kindly.",
  inputGuardrails: [noHomework],
});

try {
  await run(agent, "Do my homework");
} catch (e) {
  if (e instanceof InputGuardrailTripwireTriggered) console.log("Blocked");
}
```

## 44: What is an output guardrail?

An output guardrail checks the agent's final output before it is returned. If it trips, the run throws `OutputGuardrailTripwireTriggered`. Use it to catch things like leaked secrets, personal data or answers that break policy.

```javascript
const noEmails = {
  name: "No emails",
  execute: async ({ agentOutput }) => ({
    outputInfo: null,
    tripwireTriggered: /\S+@\S+\.\S+/.test(String(agentOutput)),
  }),
};
const agent = new Agent({
  name: "Writer",
  instructions: "...",
  outputGuardrails: [noEmails],
});
```

## 45: Which agent's guardrails run?

Input guardrails run only for the first agent in a run, because they check the user's input. Output guardrails run only for the agent that produces the final output. If you need checks inside a chain of handoffs, put them on the right agents or use tool guardrails.

## 46: What is the default model and how do you change it?

If you don't set a model, the SDK uses its default OpenAI model, which can be overridden with the `OPENAI_DEFAULT_MODEL` environment variable. You can set `model` on each agent or on a `Runner` for all agents in a run.

```javascript
const agent = new Agent({
  name: "Fast",
  instructions: "...",
  model: "gpt-5-mini",
});
```

## 47: How do you set the API key in code instead of an environment variable?

Use `setDefaultOpenAIKey`, or give the SDK your own configured OpenAI client with `setDefaultOpenAIClient`. Call them once at startup, before any run.

```javascript
import OpenAI from "openai";
import { setDefaultOpenAIKey, setDefaultOpenAIClient } from "@openai/agents";

setDefaultOpenAIKey(process.env.MY_OPENAI_KEY);
// or
setDefaultOpenAIClient(
  new OpenAI({ apiKey: process.env.MY_OPENAI_KEY, timeout: 30_000 }),
);
```

## 48: What errors can run() throw?

Common ones are `MaxTurnsExceededError` when the loop goes past `maxTurns`, `ModelBehaviorError` when the model returns something invalid such as bad JSON for a tool, `InputGuardrailTripwireTriggered` and `OutputGuardrailTripwireTriggered` from guardrails, `ToolCallError` for tool failures, and `UserError` when you misuse the SDK. They all extend `AgentsError`.

## 49: What happens when a tool throws an error?

By default the SDK catches the error, turns it into a text message, and sends it back to the model as the tool result, so the model can retry or explain the problem. You can change the message with `errorFunction` on the tool, or set it to `null` to let the error stop the run.

```javascript
const risky = tool({
  name: "lookup",
  description: "Look up an order.",
  parameters: z.object({ id: z.string() }),
  execute: async ({ id }) => fetchOrder(id),
  errorFunction: (_ctx, error) =>
    `Lookup failed: ${error.message}. Ask the user to check the ID.`,
});
```

## 50: Does the SDK work with models from other providers?

Yes. The `@openai/agents-extensions` package has an adapter for the Vercel AI SDK, so any model the AI SDK supports (Anthropic, Google, Mistral and others) can run an agent. Some features, such as hosted tools and tracing to OpenAI, are tied to OpenAI. In Python you can use LiteLLM or any OpenAI-compatible endpoint.

```javascript
import { Agent } from "@openai/agents";
import { aisdk } from "@openai/agents-extensions";
import { anthropic } from "@ai-sdk/anthropic";

const agent = new Agent({
  name: "Claude helper",
  instructions: "Be helpful.",
  model: aisdk(anthropic("claude-sonnet-5-5")),
});
```

# Moderate Questions (51-100)

## 51: How do you build a triage agent that routes to specialists?

Create the specialist agents with clear `handoffDescription` values, then list them in the triage agent's `handoffs`. The triage agent reads the request and calls the matching transfer tool.

```javascript
import { Agent, run } from "@openai/agents";

const billing = new Agent({
  name: "Billing",
  handoffDescription: "Invoices, refunds and payments.",
  instructions: "Solve billing problems.",
});
const tech = new Agent({
  name: "Tech support",
  handoffDescription: "Bugs, errors and setup help.",
  instructions: "Solve technical problems step by step.",
});

const triage = Agent.create({
  name: "Triage",
  instructions: "Find out what the user needs and hand off to the right agent.",
  handoffs: [billing, tech],
});

const result = await run(triage, "I was charged twice this month.");
console.log(result.lastAgent?.name, result.finalOutput);
```

## 52: Why use Agent.create instead of new Agent for handoffs?

`Agent.create` infers the output type from all agents in `handoffs`, so TypeScript knows `finalOutput` can be any of their output types. With `new Agent`, the type only reflects the first agent, which can be wrong when a specialist has a different `outputType`.

## 53: How do you customize a handoff with the handoff() helper?

Wrap the agent in `handoff()` to set a tool name, description, a callback when the handoff happens, input the model must send, or a filter for the history.

```javascript
import { handoff } from "@openai/agents";
import { z } from "zod";

const escalate = handoff(humanAgent, {
  toolNameOverride: "escalate_to_human",
  toolDescriptionOverride: "Use when the user is angry or asks for a person.",
  inputType: z.object({ reason: z.string() }),
  onHandoff: async (ctx, input) => {
    await logEscalation(ctx.context.userId, input?.reason);
  },
});

const triage = Agent.create({
  name: "Triage",
  instructions: "...",
  handoffs: [escalate],
});
```

## 54: What is a handoff input filter?

By default the next agent sees the whole conversation so far. An `inputFilter` changes what it sees. `removeAllTools` from `@openai/agents-core/extensions` strips earlier tool calls and results, which keeps the history short and hides internal steps.

```javascript
import { removeAllTools } from "@openai/agents-core/extensions";

const toBilling = handoff(billing, { inputFilter: removeAllTools });
```

## 55: What is RECOMMENDED_PROMPT_PREFIX?

It is a block of text from `@openai/agents-core/extensions` that explains handoffs to the model: that it is part of a multi-agent system and should transfer quietly. Put it at the start of instructions for agents that use handoffs, or use `promptWithHandoffInstructions()` to add it for you.

```javascript
import { promptWithHandoffInstructions } from "@openai/agents-core/extensions";

const triage = new Agent({
  name: "Triage",
  instructions: promptWithHandoffInstructions("Route users to the right team."),
  handoffs: [billing, tech],
});
```

## 56: How do you return structured output and use it in code?

Set `outputType` to a Zod schema. The SDK asks the model for JSON that matches it and parses it, so `finalOutput` is a typed object.

```javascript
import { z } from "zod";

const Ticket = z.object({
  category: z.enum(["billing", "bug", "other"]),
  priority: z.number().int().min(1).max(3),
  summary: z.string(),
});

const classifier = new Agent({
  name: "Classifier",
  instructions: "Classify the ticket.",
  outputType: Ticket,
});
const { finalOutput } = await run(classifier, "The app crashes when I log in!");
console.log(finalOutput.category, finalOutput.priority);
```

## 57: What is toolUseBehavior?

It decides what happens after tools run. The default `'run_llm_again'` sends the results back to the model. `'stop_on_first_tool'` uses the first tool's result as the final output. `{ stopAtToolNames: ['name'] }` stops only when a listed tool runs. A function gives full control. Stopping early saves a model call when the tool output is already the answer.

```javascript
const agent = new Agent({
  name: "Weather",
  instructions: "Always call get_weather.",
  tools: [getWeather],
  toolUseBehavior: "stop_on_first_tool",
});
```

## 58: How do you force the model to call a tool?

Set `modelSettings.toolChoice` to `'required'` to make it call some tool, or to a tool name to make it call that tool. The SDK resets the tool choice after a tool call by default (`resetToolChoice: true`) so the agent doesn't loop calling tools forever.

```javascript
const agent = new Agent({
  name: "Lookup",
  instructions: "Look up the order.",
  tools: [getOrder],
  modelSettings: { toolChoice: "get_order" },
});
```

## 59: Which modelSettings are commonly used?

`temperature` and `topP` for randomness, `maxTokens` for output length, `toolChoice` and `parallelToolCalls` for tools, `reasoning: { effort }` for reasoning models, `text: { verbosity }` for answer length on GPT-5 models, and `store` for whether OpenAI stores the response. `providerData` passes extra fields the SDK doesn't model yet.

```javascript
const agent = new Agent({
  name: "Thinker",
  instructions: "Solve the puzzle.",
  model: "gpt-5",
  modelSettings: { reasoning: { effort: "high" }, text: { verbosity: "low" } },
});
```

## 60: How do you connect to a local MCP server over stdio?

Create an `MCPServerStdio` with the command, connect it, pass it in `mcpServers`, and close it when done. The SDK lists the server's tools and adds them to the agent.

```javascript
import { Agent, run, MCPServerStdio } from "@openai/agents";

const fsServer = new MCPServerStdio({
  name: "Filesystem",
  fullCommand: "npx -y @modelcontextprotocol/server-filesystem ./docs",
});
await fsServer.connect();
try {
  const agent = new Agent({
    name: "Files",
    instructions: "Answer using the files.",
    mcpServers: [fsServer],
  });
  const result = await run(agent, "List the markdown files.");
  console.log(result.finalOutput);
} finally {
  await fsServer.close();
}
```

## 61: How do you connect to a remote MCP server?

Use `MCPServerStreamableHttp` to have your process talk to the server, or `hostedMcpTool` to have OpenAI's servers call it. The hosted option means fewer round trips through your code, but the server must be reachable from the internet.

```javascript
import { MCPServerStreamableHttp, hostedMcpTool } from "@openai/agents";

const local = new MCPServerStreamableHttp({
  name: "Docs",
  url: "http://localhost:3000/mcp",
});

const viaOpenAI = hostedMcpTool({
  serverLabel: "gitmcp",
  serverUrl: "https://gitmcp.io/openai/codex",
});
```

## 62: How do you limit which MCP tools an agent can use?

Pass a `toolFilter` on the server. `createMCPToolStaticFilter` takes `allowed` or `blocked` lists of tool names. You can also pass a function that decides per tool and per run context.

```javascript
import { MCPServerStdio, createMCPToolStaticFilter } from "@openai/agents";

const server = new MCPServerStdio({
  name: "Git",
  fullCommand: "uvx mcp-server-git",
  toolFilter: createMCPToolStaticFilter({ allowed: ["git_status", "git_log"] }),
});
```

## 63: What does cacheToolsList do on an MCP server?

By default the SDK asks the server for its tool list on every run. With `cacheToolsList: true` it keeps the first list and reuses it, which saves a round trip. Turn it on only when the server's tools don't change, or clear the cache when they do.

## 64: How do you require approval before a tool runs?

Set `needsApproval` on the tool, as `true` or as a function that decides per call. When the model calls it, the run stops and `result.interruptions` lists the pending calls. You approve or reject each, then run again with the saved state.

```javascript
const deleteFile = tool({
  name: "delete_file",
  description: "Delete a file.",
  parameters: z.object({ path: z.string() }),
  needsApproval: true,
  execute: async ({ path }) => removeFile(path),
});

let result = await run(agent, "Delete old.log");
while (result.interruptions?.length) {
  for (const item of result.interruptions) {
    const ok = await askUser(`Allow ${item.rawItem.name}?`);
    ok ? result.state.approve(item) : result.state.reject(item);
  }
  result = await run(agent, result.state);
}
console.log(result.finalOutput);
```

## 65: How do you pause a run for approval and resume it later, in another process?

Serialize the state with `result.state.toString()` and store it, for example in a database. When the user decides, load it with `RunState.fromString(agent, saved)`, approve or reject the interruptions, and call `run(agent, state)`. The agent passed in must be the same starting agent so the SDK can rebuild the graph.

```javascript
import { RunState } from "@openai/agents";

await db.save(runId, result.state.toString());

// later
const state = await RunState.fromString(agent, await db.load(runId));
for (const item of state.getInterruptions()) state.approve(item);
const resumed = await run(agent, state);
```

## 66: How do you decide approval per call?

Give `needsApproval` an async function. It receives the run context, the parsed input and the call ID, and returns `true` when a person must approve. This lets small actions run freely while large ones wait.

```javascript
const refund = tool({
  name: "refund",
  description: "Refund an order.",
  parameters: z.object({ orderId: z.string(), amount: z.number() }),
  needsApproval: async (_ctx, { amount }) => amount > 100,
  execute: async ({ orderId, amount }) => issueRefund(orderId, amount),
});
```

## 67: How do you stream a run that has a handoff and tool calls to a UI?

Loop over all events. Send text deltas from raw model events to the user, show progress for tool call items, and update the agent name on `agent_updated_stream_event`.

```javascript
const stream = await run(triage, input, { stream: true });
for await (const event of stream) {
  if (
    event.type === "raw_model_stream_event" &&
    event.data.type === "output_text_delta"
  ) {
    send({ type: "text", delta: event.data.delta });
  } else if (
    event.type === "run_item_stream_event" &&
    event.name === "tool_called"
  ) {
    send({ type: "status", text: "Working on it..." });
  } else if (event.type === "agent_updated_stream_event") {
    send({ type: "agent", name: event.agent.name });
  }
}
await stream.completed;
```

## 68: How do you pipe streamed text to a Node.js HTTP response?

Call `toTextStream({ compatibleWithNodeStreams: true })` to get a Node `Readable`, then pipe it into the response.

```javascript
import http from "node:http";

http
  .createServer(async (req, res) => {
    const stream = await run(agent, "Tell me a joke", { stream: true });
    res.writeHead(200, { "Content-Type": "text/plain; charset=utf-8" });
    stream.toTextStream({ compatibleWithNodeStreams: true }).pipe(res);
  })
  .listen(3000);
```

## 69: How do you cancel a run?

Pass an `AbortSignal` in the run options. When you abort, the SDK stops the model request and the loop. For streaming runs this lets you stop when the user closes the page.

```javascript
const controller = new AbortController();
req.on("close", () => controller.abort());
const stream = await run(agent, input, {
  stream: true,
  signal: controller.signal,
});
```

## 70: What is in a trace and where can you see it?

A trace is one end-to-end run, made of spans for agent runs, model calls, tool calls, handoffs and guardrails. By default the SDK sends traces to the OpenAI dashboard's Traces page. You can see the inputs, outputs, timings and which agent did what.

## 71: How do you group several runs into one trace?

Wrap them in `withTrace`. All runs inside share one trace, which is useful when one user request triggers several agent runs.

```javascript
import { withTrace, run } from "@openai/agents";

await withTrace("Write article", async () => {
  const outline = await run(planner, topic);
  const draft = await run(writer, outline.finalOutput);
  return run(editor, draft.finalOutput);
});
```

## 72: How do you link traces from the same conversation?

Set a `groupId` (for example the chat thread ID) in the runner config or run options. Traces with the same group ID are linked in the dashboard, so you can follow a whole conversation across many requests.

```javascript
const runner = new Runner({ workflowName: "Support chat", groupId: threadId });
```

## 73: How do you send traces to another observability tool?

Register a trace processor. `addTraceProcessor` adds one next to the default OpenAI exporter, and `setTraceProcessors` replaces them all. Many tools, such as Langfuse, Braintrust, Arize and others, publish processors for the SDK.

```javascript
import { addTraceProcessor } from "@openai/agents";

addTraceProcessor({
  async onTraceStart(trace) {},
  async onTraceEnd(trace) {
    console.log("trace done", trace.traceId);
  },
  async onSpanStart(span) {},
  async onSpanEnd(span) {},
  async shutdown() {},
  async forceFlush() {},
});
```

## 74: How do you keep sensitive data out of traces?

Set `traceIncludeSensitiveData: false` on the runner. Spans still record structure and timing, but not model inputs and outputs or tool arguments. You can also turn tracing off entirely with `tracingDisabled: true`, `setTracingDisabled(true)`, or the `OPENAI_AGENTS_DISABLE_TRACING=1` environment variable.

## 75: How do you add a custom span?

Use `createCustomSpan` inside a trace to time your own work, such as a database query, so it shows up next to model and tool spans. The span is not started for you, so call `start()` and `end()`.

```javascript
import { withTrace, createCustomSpan } from "@openai/agents";

await withTrace("Checkout", async () => {
  const span = createCustomSpan({ data: { name: "load_cart" } });
  span.start();
  try {
    await loadCart();
  } finally {
    span.end();
  }
});
```

## 76: What are lifecycle hooks?

Agents and runners are event emitters. You can listen for `agent_start`, `agent_end`, `agent_handoff`, `agent_tool_start` and `agent_tool_end` to log, collect metrics or update a UI. Listen on an agent to watch only that agent, or on a `Runner` to watch every agent in its runs.

```javascript
const runner = new Runner();
runner.on("agent_tool_start", (ctx, agent, tool) => {
  console.log(`${agent.name} is calling ${tool.name}`);
});
runner.on("agent_handoff", (ctx, from, to) => {
  console.log(`Handoff: ${from.name} -> ${to.name}`);
});
```

## 77: How do you read token usage for a run?

The run state keeps a running total. `result.state.usage` has the number of requests and the input, output and total tokens across all model calls in the run. Tools also see it on `runContext.usage` during the run.

```javascript
const result = await run(agent, "Summarize this article...");
const { requests, inputTokens, outputTokens, totalTokens } = result.state.usage;
console.log({ requests, inputTokens, outputTokens, totalTokens });
```

## 78: How do you return a fallback answer when maxTurns is exceeded?

Pass `errorHandlers` in the run options. A `maxTurns` handler can return a `finalOutput`, so the user gets a polite message instead of an exception. A `default` handler covers the other supported error kinds.

```javascript
const result = await run(agent, input, {
  maxTurns: 8,
  errorHandlers: {
    maxTurns: async () => ({
      finalOutput:
        "Sorry, this took too many steps. Please try a simpler request.",
    }),
  },
});
```

## 79: How do tool timeouts work?

Function tools accept `timeoutMs`. If `execute` takes longer, the SDK stops waiting and, by default, sends an error message to the model as the tool result so it can try something else. Set timeouts on any tool that calls the network, so one slow service can't hang the run.

```javascript
const slowSearch = tool({
  name: "search_catalog",
  description: "Search the product catalog.",
  parameters: z.object({ q: z.string() }),
  timeoutMs: 5_000,
  execute: async ({ q }) => searchCatalog(q),
});
```

## 80: How do you hide a tool for some users?

Use `isEnabled` on the tool, as a boolean or a function of the run context. A disabled tool isn't sent to the model at all, which is safer than telling the model not to use it. Handoffs also accept `isEnabled`.

```javascript
const adminTool = tool({
  name: "reset_password",
  description: "Reset a user password.",
  parameters: z.object({ email: z.string().email() }),
  isEnabled: ({ runContext }) => runContext.context.role === "admin",
  execute: async ({ email }) => resetPassword(email),
});
```

## 81: What are tool guardrails?

Tool guardrails run around a single function tool. An input guardrail checks the arguments before the tool runs, and an output guardrail checks the result before the model sees it. Each one returns allow, rejectContent (replace the result with a message) or throwException (stop the run).

```javascript
import {
  defineToolInputGuardrail,
  ToolGuardrailFunctionOutputFactory,
} from "@openai/agents";

const noProdPaths = defineToolInputGuardrail({
  name: "no_prod_paths",
  run: async ({ toolCall }) =>
    toolCall.arguments.includes("/prod/")
      ? ToolGuardrailFunctionOutputFactory.rejectContent(
          "Production paths are not allowed.",
        )
      : ToolGuardrailFunctionOutputFactory.allow(),
});

const readFile = tool({
  name: "read_file",
  description: "Read a file.",
  parameters: z.object({ path: z.string() }),
  inputGuardrails: [noProdPaths],
  execute: async ({ path }) => fs.readFile(path, "utf8"),
});
```

## 82: Do guardrails run before or at the same time as the agent?

Input guardrails run in parallel with the first model call by default, so they add little delay. If one trips, the run stops and the model result is thrown away. Set `runInParallel: false` to run the guardrail first, which costs time but avoids paying for a model call you then discard.

## 83: How do you use a model as a guardrail?

Inside `execute`, run a small, cheap agent with a structured output, and trip the wire based on its answer. Pass the run context through so tracing groups it with the main run.

```javascript
const Check = z.object({ isOffTopic: z.boolean(), reason: z.string() });
const checker = new Agent({
  name: "Topic checker",
  instructions: "Is the message unrelated to our cooking app?",
  model: "gpt-5-nano",
  outputType: Check,
});

const topicGuardrail = {
  name: "Topic",
  execute: async ({ input, context }) => {
    const r = await run(checker, input, { context });
    return {
      outputInfo: r.finalOutput,
      tripwireTriggered: r.finalOutput.isOffTopic,
    };
  },
};
```

## 84: How do you run agents in parallel?

Start several runs and await them together with `Promise.all`. This is good for independent subtasks, such as getting three draft answers or checking several sources. Combine the results in code or with another agent.

```javascript
const [pros, cons] = await Promise.all([
  run(prosAgent, topic),
  run(consAgent, topic),
]);
const summary = await run(
  judge,
  `Pros: ${pros.finalOutput}\nCons: ${cons.finalOutput}`,
);
```

## 85: What is the difference between orchestrating with the LLM and with code?

With LLM orchestration, an agent decides which tools and handoffs to use, which is flexible but less predictable. With code orchestration, your program chains runs: classify, then branch, then run the next agent. Code is cheaper, faster and easier to test. Most real apps use code for the fixed parts and let the model decide only where it adds value.

## 86: How do you chain agents with structured outputs?

Give the first agent an `outputType`, check its result in code, and pass fields to the next agent. Typed hand-offs between steps are easier to debug than passing free text.

```javascript
const Plan = z.object({ steps: z.array(z.string()) });
const planner = new Agent({
  name: "Planner",
  instructions: "Plan the task.",
  outputType: Plan,
});

const plan = await run(planner, "Launch a newsletter");
for (const step of plan.finalOutput.steps) {
  const r = await run(worker, step);
  console.log(step, "->", r.finalOutput);
}
```

## 87: How do you use stored prompts from the OpenAI dashboard?

Set `prompt` on the agent with a prompt ID, an optional version and variables. The prompt text is kept and versioned in the dashboard, so non-developers can change it without a deploy.

```javascript
const agent = new Agent({
  name: "Support",
  prompt: {
    promptId: "pmpt_123",
    version: "2",
    variables: { company: "Acme" },
  },
});
```

## 88: How do you reuse an agent with small changes?

Use `agent.clone()` with the fields you want to change. The original stays the same, so you can make variants for tests, languages or models.

```javascript
const support = new Agent({
  name: "Support",
  instructions: "Help in English.",
  model: "gpt-5-mini",
});
const supportDe = support.clone({
  name: "Support DE",
  instructions: "Hilf auf Deutsch.",
});
```

## 89: How do you use previousResponseId to save tokens?

With the Responses API, OpenAI can keep the conversation on its side. Pass `previousResponseId: result.lastResponseId` on the next run and send only the new message. The server adds the earlier context, so you don't resend history. `conversationId` does the same with a Conversations API conversation.

```javascript
const first = await run(agent, "My order is 123.");
const second = await run(agent, "When will it arrive?", {
  previousResponseId: first.lastResponseId,
});
```

## 90: How do you switch to the Chat Completions API?

Call `setOpenAIAPI('chat_completions')` once, or use `OpenAIChatCompletionsModel` for one agent. You need this for providers that only offer a Chat Completions compatible endpoint. Hosted tools and some features need the Responses API, so they won't work there.

```javascript
import OpenAI from "openai";
import { setDefaultOpenAIClient, setOpenAIAPI } from "@openai/agents";

setDefaultOpenAIClient(
  new OpenAI({ baseURL: "http://localhost:8000/v1", apiKey: "unused" }),
);
setOpenAIAPI("chat_completions");
```

## 91: How do you test an agent without calling the API?

Write a fake `Model` that returns fixed responses, or a `ModelProvider` that returns it, and pass it to the agent or runner. Test the tool functions as plain functions. Keep a smaller set of tests that call the real model, and check the shape of results rather than exact wording.

## 92: How do you validate that tools get the right arguments?

Zod checks arguments before `execute` runs. Invalid JSON or values that fail the schema are reported back to the model so it can retry. With `strict: true` (the default when the schema allows), OpenAI's structured outputs make the model produce valid arguments in the first place. Still check business rules, such as ownership of an order, inside `execute`.

## 93: What is the difference between finalOutput, newItems and history?

`finalOutput` is just the answer. `newItems` are the items created in this run, wrapped with the agent that made them: messages, tool calls, tool outputs and handoffs. `history` is the input plus the new items, ready to pass to the next run. Use `newItems` to render the steps, and `history` to keep the chat going.

## 94: How do you build a realtime voice agent?

Use `RealtimeAgent` and `RealtimeSession` from `@openai/agents/realtime`. In the browser the session uses WebRTC and handles the microphone and speaker for you. Your server creates a short-lived client key, and the browser connects with it.

```javascript
import { RealtimeAgent, RealtimeSession } from "@openai/agents/realtime";

const agent = new RealtimeAgent({
  name: "Concierge",
  instructions: "Greet the guest and help with hotel questions.",
});
const session = new RealtimeSession(agent, { model: "gpt-realtime" });
await session.connect({ apiKey: ephemeralKeyFromServer });
```

## 95: Why do browser voice agents use ephemeral keys?

Your real API key must never be shipped to the browser. Your server calls OpenAI to create a short-lived client secret and sends only that to the page. If it leaks, it expires soon and can only open a realtime session.

## 96: What can realtime agents do?

They can call tools, hand off to other realtime agents, use output guardrails on the transcript, and be interrupted when the user starts talking. The session emits events for audio, transcripts and tool calls, and `session.interrupt()` stops the current answer. Tools that take long should report progress, because users notice silence in voice.

## 97: How does the Python SDK define tools?

Python uses the `@function_tool` decorator. It reads type hints and the docstring to build the schema, so no separate schema is needed.

```python
from agents import Agent, Runner, function_tool

@function_tool
def get_weather(city: str) -> str:
    """Get the weather for a city.

    Args:
        city: The city name.
    """
    return f"Sunny in {city}"

agent = Agent(name="Weather", instructions="Use tools.", tools=[get_weather])
print(Runner.run_sync(agent, "Weather in Rome?").final_output)
```

## 98: How does the Python SDK handle context?

You pass any object as `context` to `Runner.run`, and tools receive it wrapped in `RunContextWrapper`, reading it from `.context`. The agent is generic over the context type, `Agent[MyContext]`, so type checkers can catch mistakes.

```python
from dataclasses import dataclass
from agents import Agent, Runner, RunContextWrapper, function_tool

@dataclass
class UserCtx:
    user_id: str

@function_tool
def whoami(ctx: RunContextWrapper[UserCtx]) -> str:
    """Return the current user id."""
    return ctx.context.user_id

agent = Agent[UserCtx](name="Helper", tools=[whoami])
result = await Runner.run(agent, "Who am I?", context=UserCtx(user_id="u1"))
```

## 99: What is the Python voice pipeline?

The Python SDK has a `VoicePipeline` that chains speech-to-text, an agent workflow and text-to-speech. It works with normal agents, so you can add voice to an existing text agent. For speech-to-speech with low latency, use realtime agents instead.

## 100: How do you choose between the JavaScript and Python SDKs?

Pick the one that matches your stack. They share the same ideas: agents, tools, handoffs, guardrails, sessions and tracing. JavaScript fits Node.js backends, Next.js apps and browser voice agents. Python has some extras first, such as more session backends and the voice pipeline, and fits data and ML teams. Check the docs when you need a newer feature, because they don't always ship at the same time.

# Advanced Questions (101-150)

## 101: Walk through what happens inside one call to run().

The runner starts a trace, runs input guardrails for the first agent, and builds the model input from the instructions, history, tools, handoffs and output schema. It calls the model. If the reply has a final output that matches the output type and no tool calls, the run ends after output guardrails. If it has tool calls, the runner executes them (in parallel when allowed) and loops. If it has a handoff, it switches the current agent and loops. Each loop is one turn, counted against `maxTurns`.

## 102: How does the SDK decide that a run is finished?

For a plain text agent, the run ends when the model returns a message with no tool calls or handoffs. With an `outputType`, it ends when the model returns output that parses against the schema. `toolUseBehavior` can also end it right after a tool. If none of these happen before `maxTurns`, the SDK throws `MaxTurnsExceededError` or calls your `maxTurns` error handler.

## 103: Why is the run context not sent to the model, and why does that matter for security?

The context holds things like user IDs, tokens and database clients that the model should never see or change. Because tools read identity from the context instead of from model arguments, a prompt injection can't make the agent act as another user just by writing a different ID. Always take authorization data from the context, never from tool parameters.

## 104: How would you defend an agent against prompt injection from tool results?

Treat tool output as untrusted data. Keep tools narrow and read-only where possible, put write actions behind `needsApproval`, and check permissions inside `execute` using the context. Use tool output guardrails to strip or reject suspicious content, and use `inputFilter` on handoffs so untrusted text isn't passed on blindly. Log every tool call in traces for auditing.

## 105: How does human-in-the-loop work under the hood?

When a tool with `needsApproval` is called, the runner doesn't execute it. It records a `RunToolApprovalItem`, stops the loop and returns a result with interruptions and a `RunState`. The state is a full snapshot: current agent, turn count, generated items, model responses and pending approvals. When you call `run(agent, state)` after approving or rejecting, the runner resumes from that exact point and runs or skips the tool.

## 106: What do you need to watch for when storing RunState?

The serialized state contains the conversation, which may hold personal data, so store it encrypted and expire it. It has a schema version, so plan for upgrades: a state saved by an older SDK version should be resumed before a major upgrade or handled by a migration. The context isn't fully serialized as live objects, so use `RunState.fromStringWithContext` to give it a fresh context when you resume.

## 107: How would you design a multi-agent customer support system?

Use a triage agent with handoffs to a few specialists (billing, technical, account), each with a small set of tools scoped by the user in the context. Put input guardrails on triage for abuse and off-topic requests, and `needsApproval` on refunds over a limit. Keep history in a session keyed by the ticket, group traces by ticket ID, and evaluate routing accuracy and resolution rate on recorded conversations.

## 108: When does a multi-agent setup make things worse?

Each handoff and each extra agent adds model calls, latency and new ways to fail, such as routing to the wrong specialist or loops between agents. If one agent with a few well-described tools can do the job, it is usually more reliable. Split into several agents when instructions conflict, tool lists get long, or teams need to own parts separately.

## 109: How do you prevent handoff loops?

Keep handoffs one-directional where possible, for example triage to specialists without links back. If specialists must hand back, give clear rules about when, and set a modest `maxTurns`. Watch traces for agents bouncing between each other, and use `isEnabled` on handoffs to turn off a route after it was used once in a run.

## 110: How do you control which model calls see which data?

`callModelInputFilter` in the run options runs before every model call and can edit the instructions and input items. Use it to drop old turns, redact secrets, or trim large tool outputs. Handoff `inputFilter` does the same at handoff time. This keeps context small and keeps sensitive data away from agents that don't need it.

```javascript
const result = await run(agent, input, {
  callModelInputFilter: ({ modelData }) => ({
    ...modelData,
    input: modelData.input.slice(-20),
  }),
});
```

## 111: How do you manage long conversations that outgrow the context window?

Trim or summarize old turns. You can cut history before each run, use `callModelInputFilter` to keep the last N items, or summarize older turns with a cheap agent and keep the summary as one message. With the Responses API, server-side compaction and `truncation: 'auto'` can also help. Keep important facts, like the order number, in the context or instructions so they survive trimming.

## 112: What is the trade-off between sessions, previousResponseId and sending full history?

Sending full history is simple and portable but costs more tokens and bandwidth each turn. `previousResponseId` and `conversationId` keep state on OpenAI's side, so requests are small, but you depend on stored responses and can't use them with other providers. Your own session store gives you control over retention and lets you edit history, at the cost of running storage.

## 113: How do you run tools in parallel safely?

The model can ask for several tool calls in one turn, and the SDK runs them concurrently. Make tools independent and idempotent, or set `parallelToolCalls: false` in `modelSettings` when order matters, such as "create then update". Shared resources, like a database connection from the context, must be safe for concurrent use.

## 114: How do you add retries for model calls?

The OpenAI client already retries some network errors. The SDK also has model retry settings and `retryPolicies` helpers for retrying on rate limits and server errors with backoff. Keep retries bounded and add jitter, and don't retry on validation errors, which won't fix themselves.

## 115: How do you handle rate limits when many users run agents at once?

Put a queue or concurrency limit in front of runs, retry 429 responses with backoff, and spread load across models or projects. Cache answers for repeated questions. Use smaller models for routing and guardrails, which also have higher limits. Track requests per user and stop runaway loops with `maxTurns`.

## 116: How do you write a custom model provider?

Implement the `Model` interface (`getResponse` and `getStreamedResponse`) to translate the SDK's request into your provider's API and back. Wrap it in a `ModelProvider` whose `getModel(name)` returns it, and pass that provider to a `Runner`. This lets agents pick models by name while you control routing, for example to a gateway or a self-hosted server.

## 117: What breaks when you use a non-OpenAI model?

Hosted tools (web search, file search, code interpreter, hosted MCP) only work with OpenAI's Responses API. Structured output and strict tool schemas depend on the provider's support. `previousResponseId` and Conversations API sessions are OpenAI-only. Reasoning items and some model settings don't map across providers. Test tool calling quality on the new model, because it varies a lot.

## 118: How does tracing affect performance and how do you tune it?

Spans are collected in memory and exported in batches by a background processor, so the run itself isn't slowed much. In short-lived environments such as serverless functions, call `forceFlush` on the trace provider before the function exits, or traces may be lost. Turn off sensitive data in traces for privacy, and disable tracing where you have no use for it.

## 119: What do you need to know about running the SDK on serverless or edge runtimes?

Runs must finish within the platform's time limit, so set `maxTurns` and tool timeouts. State doesn't survive between invocations, so use a session store or `RunState` serialization. Flush traces before returning. Stdio MCP servers need a process to spawn, so use HTTP MCP servers or hosted MCP on edge runtimes. Check the docs for which runtimes are supported.

## 120: How would you evaluate an agent?

Build a dataset of real tasks with expected outcomes. Score the final answer (correctness, with exact checks or an LLM judge), the path (right tools called, right handoffs, no forbidden actions) and the cost (turns, tokens, latency). Traces give you the path data. Run the suite on every prompt, model or tool change and compare with the last release.

## 121: How do you design good tool descriptions and schemas?

Name tools as verbs (`search_orders`), describe when to use them and what they return, and keep parameters few and typed with enums where possible. Add `.describe()` to Zod fields to explain each one. Return short, structured results with only what the model needs. Unclear or overlapping tools are the most common cause of wrong tool choice.

```javascript
const searchOrders = tool({
  name: "search_orders",
  description:
    "Find orders of the current user. Use before answering any order question.",
  parameters: z.object({
    status: z
      .enum(["open", "shipped", "delivered"])
      .describe("Order status to filter by"),
    limit: z.number().int().max(20).default(5),
  }),
  execute: async (args, ctx) => findOrders(ctx.context.userId, args),
});
```

## 122: How do you return large data from a tool without blowing up the context?

Return a summary, the top few results or an ID the model can use in a follow-up call, instead of full documents. Keep full data in your store and let another tool fetch a detail on demand. You can also trim tool outputs for later turns with `callModelInputFilter`.

## 123: How do you make tools idempotent and why does it matter?

The model can call a tool twice, a retry can repeat it, and a resumed run can replay steps. Make write tools take an idempotency key, such as the tool call ID or an order ID, and check it before acting. Then repeated calls return the same result instead of charging a card twice.

## 124: How do you give different users different tools in the same app?

Build the agent per request from a base agent with `clone`, or use `isEnabled` functions that read the user's role from the context. Avoid putting every tool on every agent and relying on instructions to say "don't use this", because the model can still call it.

## 125: How do you stream structured output?

With an `outputType`, the final value is parsed only when the run ends, because partial JSON may be invalid. You can still stream raw text deltas to show progress, and read the parsed `finalOutput` after `await stream.completed`. If users need partial fields early, split the task into steps that each return a small object.

## 126: How do you surface tool approvals in a streaming UI?

Listen for `run_item_stream_event` with the name `tool_approval_requested`, or check `stream.interruptions` after `await stream.completed`. Show the tool name and arguments to the user, save the state, and when they decide, approve or reject and start a new streamed run with the state.

## 127: How would you build a coding agent with this SDK?

Give it tools to read files, search code, run tests and apply patches. The SDK has `shellTool` and `applyPatchTool`, which you back with your own sandboxed shell and editor. Run everything in an isolated container, require approval for shell commands outside an allowlist, cap turns, and stream progress so the user can stop it.

## 128: What is the computer use tool and what are its risks?

`computerTool` lets a model operate a computer or browser by taking screenshots and sending clicks and key presses, through a `Computer` implementation you provide, for example with Playwright. It can reach anything on screen, so run it in a throwaway VM or browser profile without real credentials, require approval for sensitive steps, and watch for injected instructions on web pages.

## 129: How do you connect many MCP servers reliably?

Connect them at startup and reuse them across runs instead of connecting per request. Use `connectMcpServers` or a similar helper to connect a group with reconnect options, filter tools per server, and handle a failed server so the rest still work. Give tools distinct names, because two servers with the same tool name can collide.

## 130: How do you secure MCP servers used by an agent?

Only connect servers you trust or have reviewed, pin their versions, and limit their tools with filters. Run stdio servers with the least permissions, and pass credentials through environment variables, not prompts. Remote servers should use authentication. Treat tool descriptions and results from MCP servers as untrusted, since they can carry prompt injection.

## 131: How does the SDK handle model refusals?

If the model refuses to produce the structured output, the SDK raises a `ModelRefusalError`. You can catch it, or add a `modelRefusal` error handler that returns a safe final output. Show the user a clear message instead of an empty or broken result.

## 132: How do you design an agent that must always produce valid JSON for a downstream system?

Use `outputType` with a Zod schema, which uses strict structured outputs on OpenAI models so the JSON matches. Add an output guardrail for business rules the schema can't express. Handle `invalidFinalOutput` and refusal errors with an error handler or a retry. Validate again on the receiving side.

## 133: How would you implement a planner and executor pattern?

A planner agent returns a list of steps as structured output. Your code loops over the steps, running an executor agent with the right tools for each, and collects results. A final agent writes the answer from the results. Code keeps control of the loop, so you can retry a failed step, run steps in parallel, or stop early.

## 134: How do you share state between agents in one run?

Put shared mutable state in the run context, for example a `notes` array or a cart object. Tools from any agent can read and update it, and it survives handoffs. Keep it small and typed, and don't put data there that the model must reason about unless a tool returns it.

## 135: How do you track cost per user or per feature?

Read `result.state.usage` after each run and record it with the user ID, feature and model. Use `groupId` and trace metadata to tie traces to the same keys. Multiply tokens by your model prices for a cost estimate and alert on outliers, such as a single run with many turns.

## 136: What are the most common production failures with agents and how do you catch them?

Wrong tool choice, loops that hit `maxTurns`, tool errors from bad arguments, slow external APIs, and handoffs to the wrong agent. Catch them with traces, metrics on turns and tool error rates per tool, alerts on `MaxTurnsExceededError`, and a regular review of failed conversations that feeds back into your eval set.

## 137: How do you migrate from the Assistants API to the Agents SDK?

Assistants map to `Agent` definitions, threads map to sessions or Conversations API conversations, and runs map to `run()` calls. Function tools become `tool()` definitions, and file search and code interpreter become hosted tools. Move one assistant at a time, compare answers on saved threads, then switch traffic. The Assistants API is being retired in favor of the Responses API, which the SDK uses.

## 138: How does the SDK relate to the Responses API?

The SDK is a layer on top. Each model call is a Responses API request with instructions, input items and tools. The SDK adds the agent loop, tool execution, handoffs, guardrails, sessions and tracing. You could build the same loop on the raw API, but you'd be rewriting most of the SDK.

## 139: How does the SDK compare with LangGraph?

The Agents SDK is small and code-first: a loop with agents, tools and handoffs, and you write normal code for control flow. LangGraph models the app as an explicit graph with nodes, edges and checkpointed state, which gives more control for long workflows and durable execution. Choose the Agents SDK for quick, OpenAI-centered agents, and LangGraph when you need complex branching and persistence across providers.

## 140: How would you run long tasks that take hours?

Don't keep a request open. Run the agent in a background worker, save `RunState` after each step or at approvals, and let the client poll or subscribe for progress. For true durability, use a workflow engine such as Temporal, where each model or tool call is an activity that can be retried and resumed after a crash.

## 141: How do you keep agent behavior stable when you upgrade the model?

Pin model versions in config, not in scattered code. Before switching, run your eval suite on the new model and compare tool choice, output validity and cost. Roll out to a small share of traffic with traces tagged by model, then move fully. Prompts tuned for one model often need small changes for another.

## 142: How do you handle personal data in an agent system?

Keep identifiers in the context, not prompts. Redact personal data in `callModelInputFilter` when the model doesn't need it, turn off sensitive data in traces, and set `store: false` where you don't want responses stored. Set retention for sessions and serialized states, and give users a way to delete their history.

## 143: What is the role of reasoning models in agent loops?

Reasoning models think before answering, which improves tool choice and planning on hard tasks but adds latency and tokens. Use them for the planner or the hardest step, with `reasoning: { effort }` tuned, and use fast models for routing, guardrails and simple tools. The SDK keeps reasoning items in history so the model can continue its thinking across tool calls.

## 144: How do you debug an agent that calls the wrong tool?

Open the trace and look at the exact instructions, tool list and arguments the model saw. Common causes are overlapping tool descriptions, missing "when to use" guidance, too many tools, or a vague user request. Fix the descriptions, remove or disable tools that aren't needed, add an example in instructions, and add the case to your eval set.

## 145: How do you build a research agent that cites sources?

Give it `webSearchTool` or your own search tool returning title, URL and snippet. Ask for an `outputType` with an answer and a list of sources, each with a URL. Check in code that each cited URL came from a tool result in `newItems`, and drop any that didn't, to catch made-up links.

## 146: How would you deploy a voice support agent?

Use realtime agents in the browser or a phone integration (the SDK has a SIP transport for calls). Your server mints ephemeral keys and hosts the tools behind an API, since tools that touch private data should run on the server. Add output guardrails on transcripts, handoffs to a human queue, and record transcripts and traces for quality review.

## 147: What are the limits of guardrails?

Guardrails are checks, not guarantees. A model-based guardrail can miss cases or flag safe input, and a regex can be bypassed. They also run only at the edges (first input, final output, tool calls), not on every thought. Combine them with least-privilege tools, approvals for risky actions and monitoring.

## 148: How do you unit test guardrails and tools?

Both are plain async functions. Call guardrail `execute` with sample inputs and assert on `tripwireTriggered`. Call tool `execute` with arguments and a fake run context. For model-based guardrails, keep a labeled set of good and bad inputs and track precision and recall when you change the prompt or model.

## 149: How do you structure a large agent codebase?

Keep each agent in its own module with its instructions, tools and output type. Put tools in a shared folder with tests, and keep model names and limits in config. Build agents through factory functions that take the user's permissions, so tool access is decided in one place. Keep prompts in files or stored prompts so they can be reviewed and versioned.

## 150: Describe how you would take an Agents SDK prototype to production.

Pin the SDK and model versions. Add an eval suite and run it in CI. Move history to a real session store and serialize state for approvals. Scope tools by user through the context, add guardrails and approvals for risky actions, and set `maxTurns`, timeouts and error handlers. Turn on tracing with sensitive data controls, track usage and cost, and roll out gradually behind a flag.
