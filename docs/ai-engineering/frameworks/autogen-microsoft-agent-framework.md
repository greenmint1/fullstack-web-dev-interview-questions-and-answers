# AutoGen and Microsoft Agent Framework Interview Questions and Answers

_Last updated: December 9, 2026_

150 AutoGen and Microsoft Agent Framework interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target Microsoft Agent Framework 1.0 for Python (released April 2026), and AutoGen 0.4 and later (the autogen-agentchat, autogen-core and autogen-ext packages), which many existing projects still use. Code examples are in Python, and the file ends with notes on migrating from AutoGen.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AutoGen?](#1-what-is-autogen)
- [2: What is Microsoft Agent Framework?](#2-what-is-microsoft-agent-framework)
- [3: How are AutoGen and Microsoft Agent Framework related?](#3-how-are-autogen-and-microsoft-agent-framework-related)
- [4: Is AutoGen still a reasonable choice for a new project?](#4-is-autogen-still-a-reasonable-choice-for-a-new-project)
- [5: What are the main parts of AutoGen 0.4 and later?](#5-what-are-the-main-parts-of-autogen-04-and-later)
- [6: How do you install the packages?](#6-how-do-you-install-the-packages)
- [7: What is an agent in Microsoft Agent Framework?](#7-what-is-an-agent-in-microsoft-agent-framework)
- [8: What does AssistantAgent do in AutoGen?](#8-what-does-assistantagent-do-in-autogen)
- [9: How do you run a simple AutoGen agent?](#9-how-do-you-run-a-simple-autogen-agent)
- [10: What does the result of an AutoGen run contain?](#10-what-does-the-result-of-an-autogen-run-contain)
- [11: How do you read the answer from an Agent Framework run?](#11-how-do-you-read-the-answer-from-an-agent-framework-run)
- [12: What is a model client in AutoGen?](#12-what-is-a-model-client-in-autogen)
- [13: What is a chat client in Microsoft Agent Framework?](#13-what-is-a-chat-client-in-microsoft-agent-framework)
- [14: How do you give an AutoGen agent a tool?](#14-how-do-you-give-an-autogen-agent-a-tool)
- [15: How do you give an Agent Framework agent a tool?](#15-how-do-you-give-an-agent-framework-agent-a-tool)
- [16: What is a session in Microsoft Agent Framework?](#16-what-is-a-session-in-microsoft-agent-framework)
- [17: Does an AutoGen agent remember earlier runs?](#17-does-an-autogen-agent-remember-earlier-runs)
- [18: What is a team in AutoGen AgentChat?](#18-what-is-a-team-in-autogen-agentchat)
- [19: What is RoundRobinGroupChat?](#19-what-is-roundrobingroupchat)
- [20: What is SelectorGroupChat?](#20-what-is-selectorgroupchat)
- [21: What is a termination condition?](#21-what-is-a-termination-condition)
- [22: What does the Console helper do?](#22-what-does-the-console-helper-do)
- [23: How does streaming work in AgentChat?](#23-how-does-streaming-work-in-agentchat)
- [24: What is a workflow in Microsoft Agent Framework?](#24-what-is-a-workflow-in-microsoft-agent-framework)
- [25: What is an executor in Agent Framework workflows?](#25-what-is-an-executor-in-agent-framework-workflows)
- [26: What is the system message in AutoGen and the instructions in Agent Framework?](#26-what-is-the-system-message-in-autogen-and-the-instructions-in-agent-framework)
- [27: What does the description field do in an AutoGen agent?](#27-what-does-the-description-field-do-in-an-autogen-agent)
- [28: What is the event-driven runtime in AutoGen Core?](#28-what-is-the-event-driven-runtime-in-autogen-core)
- [29: What is SingleThreadedAgentRuntime?](#29-what-is-singlethreadedagentruntime)
- [30: What is RoutedAgent in AutoGen Core?](#30-what-is-routedagent-in-autogen-core)
- [31: What is a message in AutoGen Core?](#31-what-is-a-message-in-autogen-core)
- [32: How does MCP fit into AutoGen and Agent Framework?](#32-how-does-mcp-fit-into-autogen-and-agent-framework)
- [33: What is a hosted tool in Agent Framework?](#33-what-is-a-hosted-tool-in-agent-framework)
- [34: What is middleware in Agent Framework?](#34-what-is-middleware-in-agent-framework)
- [35: What is the difference between the Chat Completions API and the Responses API in Agent Framework?](#35-what-is-the-difference-between-the-chat-completions-api-and-the-responses-api-in-agent-framework)
- [36: How do you set the API key for the OpenAI clients?](#36-how-do-you-set-the-api-key-for-the-openai-clients)
- [37: How do you authenticate to Azure OpenAI or Azure AI Foundry from Agent Framework?](#37-how-do-you-authenticate-to-azure-openai-or-azure-ai-foundry-from-agent-framework)
- [38: What is the agent-as-a-tool pattern?](#38-what-is-the-agent-as-a-tool-pattern)
- [39: What is a sequential workflow?](#39-what-is-a-sequential-workflow)
- [40: What is a concurrent workflow?](#40-what-is-a-concurrent-workflow)
- [41: What is a group chat pattern?](#41-what-is-a-group-chat-pattern)
- [42: What is the Magentic-One pattern?](#42-what-is-the-magentic-one-pattern)
- [43: How do type hints matter for tools in Agent Framework?](#43-how-do-type-hints-matter-for-tools-in-agent-framework)
- [44: What events does a workflow stream?](#44-what-events-does-a-workflow-stream)
- [45: What does stop_reason tell you in AutoGen?](#45-what-does-stop_reason-tell-you-in-autogen)
- [46: How do you cancel a running AutoGen agent?](#46-how-do-you-cancel-a-running-autogen-agent)
- [47: Why do AutoGen and Agent Framework use async and await?](#47-why-do-autogen-and-agent-framework-use-async-and-await)
- [48: What is the tool call loop?](#48-what-is-the-tool-call-loop)
- [49: How do you stream a response from an Agent Framework agent?](#49-how-do-you-stream-a-response-from-an-agent-framework-agent)
- [50: Where should you look for working examples?](#50-where-should-you-look-for-working-examples)

### Moderate Questions (51-100)

- [51: How do you use a model that is not an OpenAI model with OpenAIChatCompletionClient?](#51-how-do-you-use-a-model-that-is-not-an-openai-model-with-openaichatcompletionclient)
- [52: How do you build a writer and reviewer team in AutoGen?](#52-how-do-you-build-a-writer-and-reviewer-team-in-autogen)
- [53: How do you combine termination conditions?](#53-how-do-you-combine-termination-conditions)
- [54: What is the selector prompt in SelectorGroupChat?](#54-what-is-the-selector-prompt-in-selectorgroupchat)
- [55: What does allow_repeated_speaker do?](#55-what-does-allow_repeated_speaker-do)
- [56: How do you handle tool errors in an AutoGen agent?](#56-how-do-you-handle-tool-errors-in-an-autogen-agent)
- [57: What does max_tool_iterations control?](#57-what-does-max_tool_iterations-control)
- [58: How do you get structured output from an AutoGen agent?](#58-how-do-you-get-structured-output-from-an-autogen-agent)
- [59: How do you describe tool parameters for the model in Agent Framework?](#59-how-do-you-describe-tool-parameters-for-the-model-in-agent-framework)
- [60: How do you store an Agent Framework session outside the process?](#60-how-do-you-store-an-agent-framework-session-outside-the-process)
- [61: How does AutoGen limit the history sent to the model?](#61-how-does-autogen-limit-the-history-sent-to-the-model)
- [62: Can you add tools to an Agent Framework agent for one call only?](#62-can-you-add-tools-to-an-agent-framework-agent-for-one-call-only)
- [63: How do you set model options such as temperature in Agent Framework?](#63-how-do-you-set-model-options-such-as-temperature-in-agent-framework)
- [64: How do you log every tool call in Agent Framework?](#64-how-do-you-log-every-tool-call-in-agent-framework)
- [65: How do you use an AutoGen agent as a tool for another agent?](#65-how-do-you-use-an-autogen-agent-as-a-tool-for-another-agent)
- [66: How do you build a graph of agents in AutoGen?](#66-how-do-you-build-a-graph-of-agents-in-autogen)
- [67: How do you define a workflow in Agent Framework?](#67-how-do-you-define-a-workflow-in-agent-framework)
- [68: What is the difference between ctx.send_message and ctx.yield_output?](#68-what-is-the-difference-between-ctxsend_message-and-ctxyield_output)
- [69: What does SequentialBuilder do differently from RoundRobinGroupChat?](#69-what-does-sequentialbuilder-do-differently-from-roundrobingroupchat)
- [70: How do you pause a workflow for human approval?](#70-how-do-you-pause-a-workflow-for-human-approval)
- [71: How do you add a human to an AutoGen team?](#71-how-do-you-add-a-human-to-an-autogen-team)
- [72: How do you let an AutoGen agent run code?](#72-how-do-you-let-an-autogen-agent-run-code)
- [73: What is the difference between run and run_stream in AgentChat?](#73-what-is-the-difference-between-run-and-run_stream-in-agentchat)
- [74: How do you save and restore the state of a team?](#74-how-do-you-save-and-restore-the-state-of-a-team)
- [75: How do you observe AutoGen and Agent Framework runs?](#75-how-do-you-observe-autogen-and-agent-framework-runs)
- [76: How do you test an agent without calling a real model?](#76-how-do-you-test-an-agent-without-calling-a-real-model)
- [77: What are the package names of AutoGen 0.2 and 0.4?](#77-what-are-the-package-names-of-autogen-02-and-04)
- [78: How do you track token usage in AutoGen?](#78-how-do-you-track-token-usage-in-autogen)
- [79: How do you stop a team that loops forever?](#79-how-do-you-stop-a-team-that-loops-forever)
- [80: When should you use a team and when should you use a workflow?](#80-when-should-you-use-a-team-and-when-should-you-use-a-workflow)
- [81: Why does the agent description matter in a selector team?](#81-why-does-the-agent-description-matter-in-a-selector-team)
- [82: How do you use MCP tools with an AutoGen agent?](#82-how-do-you-use-mcp-tools-with-an-autogen-agent)
- [83: How do you use MCP tools in Agent Framework?](#83-how-do-you-use-mcp-tools-in-agent-framework)
- [84: What is a risk of using hosted tools?](#84-what-is-a-risk-of-using-hosted-tools)
- [85: How do you handle errors in an Agent Framework workflow?](#85-how-do-you-handle-errors-in-an-agent-framework-workflow)
- [86: How do you choose a temperature for agents in a workflow?](#86-how-do-you-choose-a-temperature-for-agents-in-a-workflow)
- [87: What are the first steps in migrating an AutoGen AssistantAgent to Agent Framework?](#87-what-are-the-first-steps-in-migrating-an-autogen-assistantagent-to-agent-framework)
- [88: How do you replace RoundRobinGroupChat during a migration?](#88-how-do-you-replace-roundrobingroupchat-during-a-migration)
- [89: How do Agent Framework agents differ from AssistantAgent on tool use?](#89-how-do-agent-framework-agents-differ-from-assistantagent-on-tool-use)
- [90: How should you design a tool's arguments?](#90-how-should-you-design-a-tools-arguments)
- [91: How do you send an image to an agent?](#91-how-do-you-send-an-image-to-an-agent)
- [92: How do you serve an agent from a web API?](#92-how-do-you-serve-an-agent-from-a-web-api)
- [93: How do you cancel an Agent Framework run from a web request?](#93-how-do-you-cancel-an-agent-framework-run-from-a-web-request)
- [94: How do you keep prompts from growing forever in a long chat?](#94-how-do-you-keep-prompts-from-growing-forever-in-a-long-chat)
- [95: How do you show progress from a multi-agent team to a user?](#95-how-do-you-show-progress-from-a-multi-agent-team-to-a-user)
- [96: How do you handle rate limits from a model provider?](#96-how-do-you-handle-rate-limits-from-a-model-provider)
- [97: How do you prevent runaway cost in agent runs?](#97-how-do-you-prevent-runaway-cost-in-agent-runs)
- [98: What does parallel tool calling change?](#98-what-does-parallel-tool-calling-change)
- [99: How do you use Python logging with these frameworks?](#99-how-do-you-use-python-logging-with-these-frameworks)
- [100: What changed in Agent Framework Python 1.0 that affects older previews?](#100-what-changed-in-agent-framework-python-10-that-affects-older-previews)

### Advanced Questions (101-150)

- [101: How does AutoGen Core route messages to agents?](#101-how-does-autogen-core-route-messages-to-agents)
- [102: What are topics and subscriptions in AutoGen Core?](#102-what-are-topics-and-subscriptions-in-autogen-core)
- [103: What is the distributed runtime in AutoGen and what is its status in Agent Framework?](#103-what-is-the-distributed-runtime-in-autogen-and-what-is-its-status-in-agent-framework)
- [104: How would you design memory for a long-running agent?](#104-how-would-you-design-memory-for-a-long-running-agent)
- [105: How do you manage the context window in a multi-agent team?](#105-how-do-you-manage-the-context-window-in-a-multi-agent-team)
- [106: How do you control cost in a team of many agents?](#106-how-do-you-control-cost-in-a-team-of-many-agents)
- [107: What are the main security risks in agent systems built with these frameworks?](#107-what-are-the-main-security-risks-in-agent-systems-built-with-these-frameworks)
- [108: How do you add a human approval gate for a risky tool?](#108-how-do-you-add-a-human-approval-gate-for-a-risky-tool)
- [109: How does checkpointing work in Agent Framework workflows?](#109-how-does-checkpointing-work-in-agent-framework-workflows)
- [110: How do you make multi-agent runs reproducible?](#110-how-do-you-make-multi-agent-runs-reproducible)
- [111: How do you evaluate a multi-agent system?](#111-how-do-you-evaluate-a-multi-agent-system)
- [112: How do you trace a run across agents and tools?](#112-how-do-you-trace-a-run-across-agents-and-tools)
- [113: How would you scale an Agent Framework service to many users?](#113-how-would-you-scale-an-agent-framework-service-to-many-users)
- [114: What are the trade-offs of moving a SelectorGroupChat to a graph workflow?](#114-what-are-the-trade-offs-of-moving-a-selectorgroupchat-to-a-graph-workflow)
- [115: How do you handle failures inside a team run?](#115-how-do-you-handle-failures-inside-a-team-run)
- [116: How do you protect shared session state from concurrent writes?](#116-how-do-you-protect-shared-session-state-from-concurrent-writes)
- [117: How do you write a custom agent in AutoGen AgentChat?](#117-how-do-you-write-a-custom-agent-in-autogen-agentchat)
- [118: How do you write a custom agent in Agent Framework?](#118-how-do-you-write-a-custom-agent-in-agent-framework)
- [119: What does the model_info object tell the framework?](#119-what-does-the-model_info-object-tell-the-framework)
- [120: How do typed messages help in workflows?](#120-how-do-typed-messages-help-in-workflows)
- [121: How do you validate a workflow before running it?](#121-how-do-you-validate-a-workflow-before-running-it)
- [122: How do you run fan-out and fan-in steps in a workflow?](#122-how-do-you-run-fan-out-and-fan-in-steps-in-a-workflow)
- [123: How do you choose between AutoGen Core and Agent Framework for a new distributed system?](#123-how-do-you-choose-between-autogen-core-and-agent-framework-for-a-new-distributed-system)
- [124: How do you keep long-running agent state durable?](#124-how-do-you-keep-long-running-agent-state-durable)
- [125: How do you isolate tenants in a multi-tenant agent service?](#125-how-do-you-isolate-tenants-in-a-multi-tenant-agent-service)
- [126: How do you defend against prompt injection from tool output?](#126-how-do-you-defend-against-prompt-injection-from-tool-output)
- [127: How do you keep tool selection accurate when an agent has many tools?](#127-how-do-you-keep-tool-selection-accurate-when-an-agent-has-many-tools)
- [128: What is the status of A2A support in Agent Framework?](#128-what-is-the-status-of-a2a-support-in-agent-framework)
- [129: How do you test agents whose output changes each run?](#129-how-do-you-test-agents-whose-output-changes-each-run)
- [130: How do you handle streaming, cancellation and backpressure in a web app?](#130-how-do-you-handle-streaming-cancellation-and-backpressure-in-a-web-app)
- [131: How do you version tools and serialized sessions?](#131-how-do-you-version-tools-and-serialized-sessions)
- [132: When is a multi-agent system worse than one agent with tools?](#132-when-is-a-multi-agent-system-worse-than-one-agent-with-tools)
- [133: How does the Magentic pattern manage a task?](#133-how-does-the-magentic-pattern-manage-a-task)
- [134: How would you set retry policies per step in a workflow?](#134-how-would-you-set-retry-policies-per-step-in-a-workflow)
- [135: What causes memory growth in long agent processes?](#135-what-causes-memory-growth-in-long-agent-processes)
- [136: How do you pick a termination strategy for long chats?](#136-how-do-you-pick-a-termination-strategy-for-long-chats)
- [137: How do you link logs and traces to a user request?](#137-how-do-you-link-logs-and-traces-to-a-user-request)
- [138: How do you run code execution safely in an agent?](#138-how-do-you-run-code-execution-safely-in-an-agent)
- [139: How do you balance latency and cost when running agents in parallel?](#139-how-do-you-balance-latency-and-cost-when-running-agents-in-parallel)
- [140: How does AutoGen Core serialize messages?](#140-how-does-autogen-core-serialize-messages)
- [141: How do you expose an agent as a streaming HTTP service?](#141-how-do-you-expose-an-agent-as-a-streaming-http-service)
- [142: How do you use several model providers in one system?](#142-how-do-you-use-several-model-providers-in-one-system)
- [143: How do you build an audit trail for tool calls?](#143-how-do-you-build-an-audit-trail-for-tool-calls)
- [144: What makes a tool safe to retry?](#144-what-makes-a-tool-safe-to-retry)
- [145: How do you assess the risk of migrating a large AutoGen 0.2 codebase?](#145-how-do-you-assess-the-risk-of-migrating-a-large-autogen-02-codebase)
- [146: How would you design a customer support triage system with human approval?](#146-how-would-you-design-a-customer-support-triage-system-with-human-approval)
- [147: How would you build a research assistant that gathers sources and writes a report?](#147-how-would-you-build-a-research-assistant-that-gathers-sources-and-writes-a-report)
- [148: How would you design a code review pipeline with several reviewers?](#148-how-would-you-design-a-code-review-pipeline-with-several-reviewers)
- [149: How would you model a handoff between specialist agents?](#149-how-would-you-model-a-handoff-between-specialist-agents)
- [150: What should a team watch for in the Agent Framework roadmap?](#150-what-should-a-team-watch-for-in-the-agent-framework-roadmap)

---

# Easy Questions (1-50)

## 1: What is AutoGen?

AutoGen is a Microsoft framework for building AI agents and multi-agent systems on top of large language models. The 0.4 release was a rewrite with three packages: `autogen-core` (an event-driven runtime), `autogen-agentchat` (ready-made agents and teams), and `autogen-ext` (model clients, tools and executors). The older 0.2 line, published as `pyautogen`, has a different API, so new code should not copy it.

## 2: What is Microsoft Agent Framework?

Microsoft Agent Framework is the SDK that Microsoft now recommends for new agent work. It was built by the AutoGen and Semantic Kernel teams and combines ideas from both. It is available for .NET and Python, reached version 1.0 in April 2026, and covers agents, sessions, tools, MCP support, middleware and graph-style workflows.

## 3: How are AutoGen and Microsoft Agent Framework related?

Agent Framework is the successor to AutoGen and to the agent features of Semantic Kernel. AutoGen is in maintenance mode: the repository says it gets no new features, and Microsoft points new users to Agent Framework. Existing AutoGen code keeps working, and Microsoft publishes a migration guide for moving it over.

## 4: Is AutoGen still a reasonable choice for a new project?

Usually no. The repository says new users should start with Microsoft Agent Framework. AutoGen can still make sense for an existing project that works well and has no pressing need for new features, but the team should plan a migration because only bug fixes and security patches are expected from now on.

## 5: What are the main parts of AutoGen 0.4 and later?

The `autogen-core` package holds the runtime, agent base classes, messages and the model and tool interfaces. The `autogen-agentchat` package builds on it with `AssistantAgent`, teams such as `RoundRobinGroupChat`, termination conditions and a `Console` UI. The `autogen-ext` package has concrete integrations such as `OpenAIChatCompletionClient`, MCP tools and code executors.

## 6: How do you install the packages?

For AutoGen 0.4 and later, run `pip install -U autogen-agentchat "autogen-ext[openai]"`. For Microsoft Agent Framework in Python, run `pip install agent-framework`. Both need an API key for the model provider you pick, usually set as an environment variable such as `OPENAI_API_KEY`.

## 7: What is an agent in Microsoft Agent Framework?

An agent is an object that wraps a chat client and gives it instructions and tools. You call `run` on it with a message, and it sends the conversation to the model, runs any tool calls the model asks for, and returns the final answer. In Agent Framework, `Agent` keeps calling tools until it has a final answer.

## 8: What does AssistantAgent do in AutoGen?

`AssistantAgent` is the main single agent class in AgentChat. It takes a name, a model client, optional tools and a system message. Its `run` method sends a task through the model and returns the messages it produced.

## 9: How do you run a simple AutoGen agent?

Create a model client, create the agent, and await `run` with a task string. The example below asks one question and prints the text of the last message.

```python
import asyncio

from autogen_agentchat.agents import AssistantAgent
from autogen_ext.models.openai import OpenAIChatCompletionClient


async def main():
    model_client = OpenAIChatCompletionClient(model="gpt-4o")
    agent = AssistantAgent("assistant", model_client=model_client)

    result = await agent.run(task="What is 2 + 2?")
    print(result.messages[-1].content)

    await model_client.close()


asyncio.run(main())
```

## 10: What does the result of an AutoGen run contain?

The result is a `TaskResult` object. Its `messages` list holds every message produced during the run, including the task, tool calls and tool results. Its `stop_reason` field says why the run ended, which is useful when a team stops early.

## 11: How do you read the answer from an Agent Framework run?

The `run` call returns a response object, and the text of the answer is in its `text` property. The example below shows the basic pattern.

```python
import asyncio

from agent_framework import Agent
from agent_framework.openai import OpenAIChatClient


async def main():
    client = OpenAIChatClient(model="gpt-5")
    agent = Agent(name="assistant", client=client, instructions="Answer briefly.")

    result = await agent.run("What is 2 + 2?")
    print(result.text)


asyncio.run(main())
```

## 12: What is a model client in AutoGen?

A model client is the object that talks to an LLM provider. In AutoGen 0.4 and later, `OpenAIChatCompletionClient` from `autogen_ext.models.openai` is the usual choice for OpenAI and compatible APIs. Agents receive the client through their `model_client` argument, so you can swap providers without changing the agent code.

## 13: What is a chat client in Microsoft Agent Framework?

A chat client is the provider object that an `Agent` uses to call the model. You create it from a provider package, such as `OpenAIChatClient` from `agent_framework.openai` or `FoundryChatClient` for Azure AI Foundry. The client is passed to `Agent(client=...)`, or you can call `client.as_agent(...)` to create the agent.

## 14: How do you give an AutoGen agent a tool?

Write a regular Python function with type hints and a docstring, then pass it in the `tools` list. AutoGen wraps the function in a `FunctionTool` and builds the JSON schema from the hints and the docstring.

```python
from autogen_agentchat.agents import AssistantAgent


def get_weather(city: str) -> str:
    """Return the current weather for a city."""
    return f"It is sunny in {city}."


agent = AssistantAgent("assistant", model_client=model_client, tools=[get_weather])
```

## 15: How do you give an Agent Framework agent a tool?

Decorate a Python function with `@tool` from `agent_framework` and pass it in the `tools` argument. The decorator reads the type hints and the docstring to build the tool schema, and `Annotated` with `Field` can add a description for each parameter.

```python
from typing import Annotated

from agent_framework import Agent, tool
from pydantic import Field


@tool
def get_weather(location: Annotated[str, Field(description="City name")]) -> str:
    """Get the weather for a location."""
    return f"Weather in {location}: sunny"


agent = Agent(name="assistant", client=client, tools=[get_weather])
```

## 16: What is a session in Microsoft Agent Framework?

A session holds the conversation history for one ongoing chat. You create it with `agent.create_session()` and pass it to each `run` call, so the agent can refer back to earlier turns. The session is the place where history lives, which replaces the older thread concept from preview releases.

## 17: Does an AutoGen agent remember earlier runs?

Yes. An `AssistantAgent` keeps its message history between calls to `run` on the same object, so a follow-up question can refer to the earlier answer. To start fresh, call `await agent.on_reset(cancellation_token)` or create a new agent. Teams behave the same way with their own shared history.

## 18: What is a team in AutoGen AgentChat?

A team is a group of agents that take turns on a shared task. All agents see the same conversation, and the team stops when a termination condition is met. `RoundRobinGroupChat` and `SelectorGroupChat` are the two team types most often used.

## 19: What is RoundRobinGroupChat?

`RoundRobinGroupChat` is a team where agents speak in a fixed order, one after another, and the list repeats until the run ends. It suits simple writer and reviewer loops. Because the order is fixed, it is predictable and cheap to reason about.

## 20: What is SelectorGroupChat?

`SelectorGroupChat` is a team where a language model chooses the next speaker based on the conversation so far. Each agent needs a clear `description`, because the selector reads those descriptions to decide who should speak. It is more flexible than a round robin but costs an extra model call per turn.

## 21: What is a termination condition?

A termination condition tells a team when to stop. AgentChat includes conditions such as `MaxMessageTermination` (stop after N messages) and `TextMentionTermination` (stop when a word appears in a message). You can join conditions with `|` (either) or `&` (both).

## 22: What does the Console helper do?

`Console` from `autogen_agentchat.ui` prints the messages of a run as they happen. It accepts the stream returned by `team.run_stream(...)` and returns the final result. It is meant for quick scripts and debugging, not for production output.

## 23: How does streaming work in AgentChat?

`run_stream` on an agent or team returns an async iterator. It yields each message as soon as it is produced, which means you can show progress to a user while the team is still working. The final item is the `TaskResult`.

## 24: What is a workflow in Microsoft Agent Framework?

A workflow is a graph of steps that passes typed messages along edges. Each step is an executor. Steps can be plain functions, agents or nested workflows. The workflow runs a step when its input arrives, which is the main difference from a team where the model chooses who speaks.

## 25: What is an executor in Agent Framework workflows?

An executor is one node in a workflow graph. It is usually a function decorated with `@executor`, and it receives a message plus a `WorkflowContext`. It sends output to the next node with `ctx.send_message` or returns a final result with `ctx.yield_output`.

## 26: What is the system message in AutoGen and the instructions in Agent Framework?

Both set the standing behavior of an agent. In AutoGen, `system_message` on `AssistantAgent` is sent with every model call. In Agent Framework, the `instructions` argument on `Agent` plays the same role. Use them for the role, tone and rules, and keep the user task in the `run` call.

## 27: What does the description field do in an AutoGen agent?

The `description` is a short summary of what the agent does, and it is shown to other agents or to the selector. In `SelectorGroupChat`, the model reads these descriptions to pick the next speaker. It is separate from `system_message`, which tells the agent how to behave.

## 28: What is the event-driven runtime in AutoGen Core?

AutoGen Core is built on an actor-style runtime. Agents do not call each other directly. They send messages through the runtime, and the runtime delivers each message to the agent that handles that message type. This makes it possible to run agents in the same process or across machines.

## 29: What is SingleThreadedAgentRuntime?

`SingleThreadedAgentRuntime` is the in-process runtime in `autogen_core`. You register agent types with it, start it, publish or send messages, and stop it when the work is idle. It is the simplest way to run Core agents on one machine.

## 30: What is RoutedAgent in AutoGen Core?

`RoutedAgent` is a base class for Core agents. You add handler methods with the `@message_handler` decorator, and the base class sends each incoming message to the matching handler based on its type. It keeps the message dispatch code out of your agent logic.

## 31: What is a message in AutoGen Core?

A message is a plain data object, often a dataclass or Pydantic model, that agents send to each other through the runtime. Messages should be serializable, because a distributed runtime has to move them over the network. Keep message contents simple and explicit.

## 32: How does MCP fit into AutoGen and Agent Framework?

MCP (Model Context Protocol) is a standard way to expose tools from a separate server. AutoGen provides MCP support through `autogen_ext.tools.mcp`, with a workbench that lists the server's tools for an agent. Agent Framework has MCP tool classes such as `MCPStdioTool` and `MCPStreamableHTTPTool`, which you pass in the `tools` list of an `Agent`.

## 33: What is a hosted tool in Agent Framework?

A hosted tool is a tool that the model provider runs for you, not your code. Examples in the migration guide are a code interpreter, file search and web search, which run on the provider's side of the API. You turn them on by passing the hosted tool object in the `tools` list, and the model decides when to use them.

## 34: What is middleware in Agent Framework?

Middleware is code that runs around agent calls and function calls, so you can log, change, or block them. You can write it as a function or as a class. It is a good place for audit logs, input checks and timing data without changing the agents themselves.

## 35: What is the difference between the Chat Completions API and the Responses API in Agent Framework?

The Chat Completions API is the older message-based endpoint that most providers support. The Responses API is newer and supports features such as hosted tools and some reasoning model options. Agent Framework has `OpenAIChatCompletionClient` for the first and `OpenAIChatClient` for the second, and the migration guide notes that AutoGen has no Responses client.

## 36: How do you set the API key for the OpenAI clients?

Both the AutoGen and Agent Framework OpenAI clients read the `OPENAI_API_KEY` environment variable when you do not pass a key. Keep the key in the environment or a secret store, and never put it in source code. For Azure, the clients use Azure identity instead of a plain key.

## 37: How do you authenticate to Azure OpenAI or Azure AI Foundry from Agent Framework?

You use a credential object from the `azure-identity` package. For local development, `AzureCliCredential` reuses the login from the Azure CLI. In production, `DefaultAzureCredential` or a managed identity is the usual choice, so no key is stored in code.

## 38: What is the agent-as-a-tool pattern?

Agent-as-a-tool means you wrap one agent so another agent can call it like a function. The outer agent decides when to ask the inner agent for help, and gets back a text answer. In AutoGen you can use `AgentTool` from `autogen_agentchat.tools`, and Agent Framework supports the same idea through its agent tools.

## 39: What is a sequential workflow?

A sequential workflow runs a list of agents or steps one after another, passing the output of each step to the next. In Agent Framework, `SequentialBuilder` from `agent_framework.orchestrations` builds this pattern from a list of participants. It is the Agent Framework version of a round robin with a fixed plan.

## 40: What is a concurrent workflow?

A concurrent workflow sends the same input to several agents at once and collects their outputs. Agent Framework provides `ConcurrentBuilder` for this. It fits tasks like getting several independent opinions or reviews in parallel.

## 41: What is a group chat pattern?

A group chat is a set of agents that share one conversation and take turns, usually with a manager or selector choosing the next speaker. AutoGen's `RoundRobinGroupChat` and `SelectorGroupChat` are group chats. Agent Framework covers similar cases with workflows and orchestration builders.

## 42: What is the Magentic-One pattern?

Magentic-One is a multi-agent pattern where a manager agent keeps a plan of the task and a progress record, then assigns work to specialist agents. AutoGen ships it as `MagenticOneGroupChat`, and Agent Framework has a Magentic orchestration built with `MagenticBuilder`. The pattern is useful for open-ended research tasks where the steps are not known in advance.

## 43: How do type hints matter for tools in Agent Framework?

The `@tool` decorator reads the function's type hints to build the JSON schema the model sees. A parameter typed as `str` becomes a string field, and `int` becomes an integer field. Missing or vague hints lead to bad tool calls, so write them carefully.

## 44: What events does a workflow stream?

When you call a workflow with `stream=True`, it yields events as steps run. Events include step outputs, progress updates and requests that need an answer from a person. Your code checks each event's type and handles it, which is how a UI can show live progress.

## 45: What does stop_reason tell you in AutoGen?

`stop_reason` is a text field on the `TaskResult`. It explains why the run ended, such as a termination condition being met or the run being cancelled. Checking it in code helps you tell a normal finish from a team that ran out of turns.

## 46: How do you cancel a running AutoGen agent?

Pass a `CancellationToken` to the `run` call and call its `cancel` method from another task. The agent checks the token while it waits on the model or a tool and stops early. Use this for user cancel buttons and timeouts.

## 47: Why do AutoGen and Agent Framework use async and await?

Model calls and tool calls take a long time and wait on the network. Both frameworks are async, so one process can wait on many calls at once. Run the top-level code with `asyncio.run(main())` and await every `run` call inside it.

## 48: What is the tool call loop?

The tool call loop is the cycle where the model asks for a tool, the framework runs the tool, sends the result back, and the model reads it. The loop repeats until the model answers without asking for another tool. Agent Framework runs this loop by default, while AutoGen's `AssistantAgent` runs one round unless you raise `max_tool_iterations`.

## 49: How do you stream a response from an Agent Framework agent?

Call `agent.run` with `stream=True` and loop over the result with `async for`. Each chunk holds a part of the text as it arrives. Collect the chunks if you also need the full answer at the end.

```python
async for chunk in agent.run("Tell me a short story.", stream=True):
    if chunk.text:
        print(chunk.text, end="", flush=True)
```

## 50: Where should you look for working examples?

The official repositories have a `samples` folder. For Agent Framework, look at `python/samples` in the `microsoft/agent-framework` repository, which is grouped by topic such as agents, workflows and providers. For AutoGen 0.4 and later, the docs site and the `python/packages` folder of `microsoft/autogen` show current usage. Samples are the fastest way to check a current API.

# Moderate Questions (51-100)

## 51: How do you use a model that is not an OpenAI model with OpenAIChatCompletionClient?

Pass the model name and, when the endpoint is OpenAI compatible, a `base_url`. If the model name is not in AutoGen's built-in list, you must also pass `model_info` with flags for vision, function calling and JSON output. Without those flags, AgentChat may refuse to send tools or images to the model.

```python
from autogen_core.models import ModelInfo
from autogen_ext.models.openai import OpenAIChatCompletionClient

client = OpenAIChatCompletionClient(
    model="my-local-model",
    base_url="http://localhost:8000/v1",
    api_key="not-needed",
    model_info=ModelInfo(
        vision=False,
        function_calling=True,
        json_output=True,
        family="unknown",
        structured_output=False,
    ),
)
```

## 52: How do you build a writer and reviewer team in AutoGen?

Create two `AssistantAgent` objects with clear system messages, put them in a `RoundRobinGroupChat`, and end the run when the reviewer writes a word such as APPROVE. The writer drafts, the reviewer comments, and the loop continues until the approval word appears.

```python
from autogen_agentchat.agents import AssistantAgent
from autogen_agentchat.conditions import TextMentionTermination
from autogen_agentchat.teams import RoundRobinGroupChat

writer = AssistantAgent("writer", model_client=model_client,
    system_message="Write a short product description. Revise it when asked.")
reviewer = AssistantAgent("reviewer", model_client=model_client,
    system_message="Review the draft. Reply APPROVE when it is good.")

team = RoundRobinGroupChat(
    [writer, reviewer],
    termination_condition=TextMentionTermination("APPROVE"),
)
result = await team.run(task="Describe a reusable water bottle.")
```

## 53: How do you combine termination conditions?

Use `|` to stop when any condition is true and `&` to stop only when all of them are true. A common setup is an approval word or a hard turn limit, so a team cannot run forever. Always include a limit such as `MaxMessageTermination` when you use an open-ended team.

```python
from autogen_agentchat.conditions import MaxMessageTermination, TextMentionTermination

termination = TextMentionTermination("APPROVE") | MaxMessageTermination(20)
```

## 54: What is the selector prompt in SelectorGroupChat?

The selector prompt is the text the team sends to the model to choose the next speaker. It includes the candidate agent names and descriptions and the conversation so far. You can override it with the `selector_prompt` argument when the default choice is poor, for example when the agents overlap in role.

## 55: What does allow_repeated_speaker do?

By default a `SelectorGroupChat` will not pick the same agent twice in a row. Setting `allow_repeated_speaker=True` lets the selector choose the last speaker again. This helps when one agent needs several turns in a row, such as a planner that keeps refining a list.

## 56: How do you handle tool errors in an AutoGen agent?

If a tool raises an exception, AutoGen returns the error text to the model as the tool result. The model can then try again or explain the failure. Catch expected errors in the tool and return a clear message yourself, so the model gets useful text instead of a stack trace.

## 57: What does max_tool_iterations control?

`max_tool_iterations` sets how many model and tool rounds an `AssistantAgent` can run in a single `run` call. The default is 1, which means one tool call and then the agent answers. Raise it when a task needs several tool calls in a row.

```python
agent = AssistantAgent("assistant", model_client=model_client,
    tools=[search, fetch_page], max_tool_iterations=5)
```

## 58: How do you get structured output from an AutoGen agent?

Set `output_content_type` on `AssistantAgent` to a Pydantic model. The agent asks the model for JSON that matches the model, and the final message content is that typed object. Use it when the next step of your code needs fields rather than free text.

## 59: How do you describe tool parameters for the model in Agent Framework?

Use `Annotated` with `Field(description=...)` on each parameter. The description becomes part of the tool schema, so the model knows what value to pass. Good descriptions reduce wrong arguments more than any prompt change.

## 60: How do you store an Agent Framework session outside the process?

A session keeps history in a history provider. You can write a custom provider that saves messages to Redis or a database, or use one of the samples in the Agent Framework repository. Storing sessions outside the process lets a web server restart or scale out without losing a user's chat.

## 61: How does AutoGen limit the history sent to the model?

AutoGen uses a model context object from `autogen_core.model_context`. `UnboundedChatCompletionContext` keeps every message, while `BufferedChatCompletionContext` keeps only the last N messages. Pass the context to the agent so long conversations do not overflow the model's context window.

## 62: Can you add tools to an Agent Framework agent for one call only?

Yes. `agent.run` accepts a `tools` keyword argument, and the tools you pass apply only to that call. This is useful when a tool depends on the current user or request and should not be on the agent for every turn.

## 63: How do you set model options such as temperature in Agent Framework?

Pass them in `default_options` when you create the agent, or in the `options` dictionary of a single `run` call. The migration guide shows `default_options={"temperature": 0.7, "max_tokens": 1000}` on the agent, and `options={"tool_choice": "auto"}` on a call.

## 64: How do you log every tool call in Agent Framework?

Write a function middleware that receives the function invocation context and logs the tool name and arguments before calling the next step. Logging the result after the call gives you an audit trail. This keeps the logging in one place instead of inside each tool.

## 65: How do you use an AutoGen agent as a tool for another agent?

Wrap the inner agent with `AgentTool` from `autogen_agentchat.tools` and put the wrapper in the outer agent's `tools` list. The outer agent calls the tool with a text request and receives the inner agent's final answer. Use this for a specialist, such as a writer, that the coordinator calls when it needs help.

```python
from autogen_agentchat.tools import AgentTool

writer_tool = AgentTool(agent=writer)
coordinator = AssistantAgent("coordinator", model_client=model_client, tools=[writer_tool])
```

## 66: How do you build a graph of agents in AutoGen?

Use `DiGraphBuilder` to add agents as nodes and add edges, with an optional condition on each edge. Then pass the graph to `GraphFlow` with the list of participants. The condition is a function that reads the last message, so a reviewer can send the work back to the writer or forward it to an editor.

## 67: How do you define a workflow in Agent Framework?

Use `WorkflowBuilder` with a start executor, add edges between executors with `add_edge`, and call `build()`. Each executor is a function decorated with `@executor` and typed with `WorkflowContext`. The graph is then run with `await workflow.run(...)`.

```python
from typing_extensions import Never

from agent_framework import WorkflowBuilder, WorkflowContext, executor


@executor(id="draft")
async def draft(topic: str, ctx: WorkflowContext[str]) -> None:
    response = await writer.run(f"Write a short post about {topic}.")
    await ctx.send_message(response.text)


@executor(id="review")
async def review(text: str, ctx: WorkflowContext[Never, str]) -> None:
    response = await reviewer.run(f"Review this post:\n{text}")
    await ctx.yield_output(response.text)


workflow = (
    WorkflowBuilder(start_executor=draft)
    .add_edge(draft, review)
    .build()
)
```

## 68: What is the difference between ctx.send_message and ctx.yield_output?

`ctx.send_message` passes a value to the next executors connected by edges, so the workflow keeps going. `ctx.yield_output` emits a result that leaves the workflow as output. The type argument on `WorkflowContext` tells the reader which of the two a step can do, for example `WorkflowContext[Never, str]` means the step only yields output.

## 69: What does SequentialBuilder do differently from RoundRobinGroupChat?

Both run agents in order, but `SequentialBuilder` passes the output of each step to the next as a fixed pipeline. `RoundRobinGroupChat` shares one conversation among all agents, so each agent sees every message. Choose the pipeline when each step only needs the previous result.

## 70: How do you pause a workflow for human approval?

An executor can ask for input by sending a request event, and the workflow then pauses. Your code reads the `request_info` event from the stream, shows it to a person, and resumes the workflow with `workflow.run(responses={request_id: reply}, stream=True)`. The Magentic sample uses this to approve a plan.

## 71: How do you add a human to an AutoGen team?

`UserProxyAgent` from `autogen_agentchat.agents` stands in for a person. When the team reaches this agent, the run waits for typed input from the user. Use it in a `SelectorGroupChat` or round robin team when a human should review each step.

## 72: How do you let an AutoGen agent run code?

Use a code executor from `autogen_ext.code_executors` together with `CodeExecutorAgent`, or give the agent a tool that calls the executor. The local command line executor runs code on the host, which is risky. Use a Docker based executor, with no network access, for any code from a model.

## 73: What is the difference between run and run_stream in AgentChat?

`run` waits until the agent or team finishes and returns one `TaskResult`. `run_stream` returns an async iterator that yields each message as it is produced, and ends with the `TaskResult`. Use `run` for batch jobs and `run_stream` for a UI that must show progress.

## 74: How do you save and restore the state of a team?

Call `save_state()` on the team to get a dictionary with the message history and agent state, then store it as JSON. Later, create the same team and call `load_state(state)` before running it again. Save state after each run to resume a conversation after a restart.

## 75: How do you observe AutoGen and Agent Framework runs?

Both frameworks emit OpenTelemetry traces, so you can send spans for model calls, tool calls and agent turns to a tracing backend. AutoGen also logs events through Python's `logging` module, under logger names that start with `autogen_agentchat`. Turn on the logs and tracing early so you can debug multi-agent runs.

## 76: How do you test an agent without calling a real model?

AutoGen provides `ReplayChatCompletionClient` in `autogen_ext.models.replay`. It returns a fixed list of responses in order, so the test is repeatable and free. Use it for unit tests of teams and termination logic, and keep a few live tests for real model behavior.

## 77: What are the package names of AutoGen 0.2 and 0.4?

AutoGen 0.2 is published as `pyautogen`, with imports such as `autogen` and `AssistantAgent` from that package. AutoGen 0.4 and later split into `autogen-core`, `autogen-agentchat` and `autogen-ext`, with imports from `autogen_agentchat` and similar names. The APIs are not compatible, so you cannot upgrade by changing a version number alone.

## 78: How do you track token usage in AutoGen?

Model responses include usage data, and AgentChat keeps it on the messages that came from the model. Sum the prompt and completion tokens from those messages after a run. Track the totals per user or per task to catch cost spikes early.

## 79: How do you stop a team that loops forever?

Add a `MaxMessageTermination` or a turn limit to the termination condition, and keep the limit lower than the budget you can spend. Also write system messages that say when an agent should stop and report. A hard limit protects you when the model ignores the instructions.

## 80: When should you use a team and when should you use a workflow?

A team lets the model decide who speaks next, which suits open discussion and brainstorming. A workflow has a fixed graph, so every step, branch and output is known in advance. Use workflows for business processes that need predictable paths, and teams for tasks where the order of steps is hard to fix.

## 81: Why does the agent description matter in a selector team?

The selector model reads each agent's `description` to choose who should speak. A vague description, or two agents with the same description, leads to the wrong speaker or a loop between two agents. Write each description as a one-line statement of the agent's job.

## 82: How do you use MCP tools with an AutoGen agent?

Create an `McpWorkbench` from `autogen_ext.tools.mcp` with server parameters such as `StdioServerParams`, then pass the workbench to the agent. The agent gets the server's tools and calls them when it needs them. Start the server process once and reuse the workbench across runs.

## 83: How do you use MCP tools in Agent Framework?

Create an `MCPStdioTool` for a local server started by a command, or an `MCPStreamableHTTPTool` for a remote server, and pass it in the `tools` list of an `Agent`. The migration guide shows both. Keep the server connection open for the life of the agent, not one connection per call.

## 84: What is a risk of using hosted tools?

The provider runs the hosted tool, so the input and output go through their service. You have less control over how the tool behaves and what it logs. Check the provider's data policy before sending private data to a hosted tool.

## 85: How do you handle errors in an Agent Framework workflow?

Catch the errors inside an executor that you expect, such as a timeout or a bad input, and send a clear error message to the next step. Let unexpected errors surface to the caller, so you do not hide bugs. Log the executor id with the error to find the failing step quickly.

## 86: How do you choose a temperature for agents in a workflow?

Use a low temperature for steps that extract data, classify or call tools, because repeatable output matters more than variety. Use a higher temperature for brainstorming or creative writing steps. Set the value per agent in `default_options`, so each step can differ.

## 87: What are the first steps in migrating an AutoGen AssistantAgent to Agent Framework?

Replace the model client with an Agent Framework chat client, and create an `Agent` with the same name and `instructions` in place of `system_message`. Convert each tool to a function with `@tool`, then decide whether the agent should loop on tools by default. Finally, replace calls that depend on the message list with sessions.

## 88: How do you replace RoundRobinGroupChat during a migration?

A fixed round robin of two or more agents maps to `SequentialBuilder` when each agent works on the previous result. If every agent must see the full conversation, keep the team logic in a workflow with an explicit loop. The migration guide compares the two models and shows the code for each.

## 89: How do Agent Framework agents differ from AssistantAgent on tool use?

`Agent` keeps calling tools until it can give a final answer, with built-in limits to stop endless loops. `AssistantAgent` only does one tool round unless you raise `max_tool_iterations`. When you move code over, check that the new default behavior is what the task needs.

## 90: How should you design a tool's arguments?

Use simple types, such as strings, numbers and enums, and avoid deeply nested objects. Give each argument a clear name and description, and return results in a short, structured text form. Smaller tool schemas lead to fewer wrong calls.

## 91: How do you send an image to an agent?

AutoGen uses multimodal message types in `autogen_agentchat.messages` together with `autogen_core.Image`. Agent Framework uses `Message` and `Content` objects, where the content holds the image data. The chosen model must support vision, or the image is refused.

## 92: How do you serve an agent from a web API?

Create one session per user or chat, store it, and call `agent.run` with that session inside your route handler. Use the streaming form to send tokens to the client as they arrive. Keep agent objects shared, and keep session data separate per user.

## 93: How do you cancel an Agent Framework run from a web request?

Cancel the asyncio task that runs the agent, or stop reading the stream when the client disconnects. Wrap the call in a timeout with `asyncio.wait_for` for a hard limit. Clean up tool connections after a cancel, so they are not left open.

## 94: How do you keep prompts from growing forever in a long chat?

Summarize older turns into a short note and keep only the latest messages in the session or model context. You can use a buffered context in AutoGen or a custom history provider in Agent Framework. Test that the summary keeps the facts the user cares about.

## 95: How do you show progress from a multi-agent team to a user?

Use `run_stream` in AgentChat or the event stream of a workflow. Map each message to a UI event, such as "writer is drafting" or "reviewer replied". Progress events make long runs feel faster and help you spot loops early.

## 96: How do you handle rate limits from a model provider?

Retry with exponential backoff and jitter on rate limit errors, and cap the number of retries. Some model clients have their own retry settings, so check the client options first. Queue long jobs so many runs do not hit the provider at once.

## 97: How do you prevent runaway cost in agent runs?

Set turn limits, tool iteration limits and a token budget per task, and stop the run when the budget is spent. Log the usage for each run so you can see which agent costs the most. Use a smaller model for simple steps like routing.

## 98: What does parallel tool calling change?

When a model can ask for several tools in one reply, the framework can run them together. That makes a task faster, but the tools must be safe to run at the same time. Avoid parallel calls to tools that write to the same resource.

## 99: How do you use Python logging with these frameworks?

Configure the standard `logging` module at startup, then set the level for the framework loggers you need. Keep debug logs off in production because they can include prompts and user data. Send logs to the same place as your other service logs.

## 100: What changed in Agent Framework Python 1.0 that affects older previews?

Version 1.0 removed the compatibility surfaces that stayed in place during the preview releases. The older thread type is gone, and session-based APIs replace it. Code written against a preview should be updated to use sessions and the 1.0 names before upgrading.

# Advanced Questions (101-150)

## 101: How does AutoGen Core route messages to agents?

Each agent instance has an `AgentId`, which is a type name plus a key. Messages sent with `send_message` go to one agent id, and the runtime creates the agent on first use if it is registered for that type. Messages published with `publish_message` go to every agent subscribed to a topic. The runtime owns the mailboxes, so agent code never calls another agent directly.

## 102: What are topics and subscriptions in AutoGen Core?

A topic is a named channel, and a subscription maps a topic to an agent type. A `TypeSubscription` says that every message published to a topic type should go to agents of one type, with each agent keyed by the topic source. This is how you build pub-sub style systems where new agents join without the publisher knowing about them.

## 103: What is the distributed runtime in AutoGen and what is its status in Agent Framework?

AutoGen Core includes a gRPC based worker runtime, so agents can run on several processes or machines and still exchange messages. Agent Framework currently focuses on single process setups, and Microsoft's migration notes say distributed execution is planned. For a new system that must span machines today, check the Agent Framework roadmap before choosing it.

## 104: How would you design memory for a long-running agent?

Split memory into short term (the current session), working notes (a summary the agent writes), and long term facts (a store such as a database or vector index). Read only the memory that the current task needs. Give each memory item a source and a timestamp so stale facts can be removed.

## 105: How do you manage the context window in a multi-agent team?

Every agent in a shared team sees the shared history, so the history grows with each turn. Use a buffered or summarizing model context to cap it, or give each agent a private view with only the messages it needs. Track token counts per agent to see which one is expanding the prompt.

## 106: How do you control cost in a team of many agents?

Count model calls per run, not only per user request, because a selector adds one call per turn and each agent adds more. Set a cap on turns and tool iterations, use cheaper models for routing and summaries, and cache tool results that do not change. Check the cost of a full run on a sample task before rolling out.

## 107: What are the main security risks in agent systems built with these frameworks?

Prompt injection is the top risk: text from a web page or a document can tell the model to call a tool in a harmful way. Other risks are tools with too much power, code execution without a sandbox, and secrets in prompts or logs. Use least privilege for each tool, validate tool arguments in code, and keep secrets out of the model context.

## 108: How do you add a human approval gate for a risky tool?

Put the approval step in the tool itself or in a workflow executor before the tool runs. The executor sends a request event, and the workflow waits until a person approves or rejects it. Record the approval decision, the request and the arguments, so the action can be audited.

## 109: How does checkpointing work in Agent Framework workflows?

A workflow can save its state to checkpoint storage at each step. If the process stops, you can resume from the last checkpoint, and completed steps are not run again. This is important for long tasks and for workflows that wait on a human for hours. Choose storage that survives restarts, and make steps safe to run again if a checkpoint happens after a side effect.

## 110: How do you make multi-agent runs reproducible?

Use a fixed model version, a low temperature and a fixed seed when the provider supports one. Replay recorded model responses in tests, and store the full message trace of each run. Perfect reproduction is rarely possible, so aim for traces that let you explain any run.

## 111: How do you evaluate a multi-agent system?

Evaluate the final output against a set of reference tasks, and also check the trajectory: which agents spoke, which tools were called and how many turns were used. Score failures by type, such as wrong answer, loop, or tool error. Run the same eval after each change to the prompts, tools or team setup.

## 112: How do you trace a run across agents and tools?

Use OpenTelemetry spans for each agent turn, model call and tool call, and attach the session or task id to every span. A parent span for the whole task lets you see total time and cost. Sample traces in production but keep error traces at full rate.

## 113: How would you scale an Agent Framework service to many users?

Keep agent objects stateless and store sessions in an external store, so any server instance can handle any request. Limit the concurrency per user and per provider account. Put a queue in front of long jobs so a spike does not exhaust model rate limits.

## 114: What are the trade-offs of moving a SelectorGroupChat to a graph workflow?

A graph is more predictable, cheaper per step and easier to test, because each edge is explicit. You lose the flexible speaker choice that a selector gives, so new paths must be added as code. Keep the selector where discussion really needs it, and use a graph where the steps are known.

## 115: How do you handle failures inside a team run?

Tool exceptions are sent back to the model, but model timeouts and network errors are raised to the caller. Wrap the run in a try block, record the partial messages, and decide whether to retry the whole run or resume from saved state. Retrying a run that already called a paid or side-effect tool needs care, so make tools idempotent where you can.

## 116: How do you protect shared session state from concurrent writes?

Two requests that write to the same session can interleave and corrupt the history. Serialize work per session with a lock or a queue, and keep each session on one worker when possible. Check the store's write semantics before you assume safety.

## 117: How do you write a custom agent in AutoGen AgentChat?

Subclass `BaseChatAgent` from `autogen_agentchat.agents`, declare the message types it can produce, and implement `on_messages` to return a `Response`. Implement `on_reset` to clear your own state. Use this when the behavior is code, such as a rule engine or an API call, rather than a model.

## 118: How do you write a custom agent in Agent Framework?

Subclass `BaseAgent` and implement the run methods, which accept messages and an optional session. Keep custom state in the session's `state` dictionary instead of on the object, so the state survives restarts and is separate per user. Use this when an agent needs logic that is not a model call.

## 119: What does the model_info object tell the framework?

`ModelInfo` describes what a model can do, such as vision, function calling, JSON output and the model family. The agent uses these flags to decide whether to send tools or images. A wrong flag leads to silent failures, so test each new model with a real tool call before using it.

## 120: How do typed messages help in workflows?

`WorkflowContext` takes type arguments for the messages an executor sends and the outputs it yields. These types document the graph and let you catch mismatches early in tests or type checkers. Keep message types small and explicit, such as a Pydantic model for a draft with a title and body.

## 121: How do you validate a workflow before running it?

Build it in a test so any error in the graph shows up before deployment, then run a small input through each path. Check that every executor is reachable and every path has an output or a terminal step. Keep one test per branch, so a broken edge shows up in CI.

## 122: How do you run fan-out and fan-in steps in a workflow?

Connect one executor to several downstream executors for fan-out, so they run in parallel. Then connect each of them to a single aggregator for fan-in, and have the aggregator wait for all results. The `ConcurrentBuilder` helper covers the common case of running the same input through several agents.

## 123: How do you choose between AutoGen Core and Agent Framework for a new distributed system?

Agent Framework is the recommended SDK for new agent work, but its distributed execution is still on the roadmap at the time of writing. AutoGen Core already has a distributed runtime, but AutoGen is in maintenance mode. For a system that must run across machines now, weigh an existing, tested runtime against the cost of building the missing parts yourself.

## 124: How do you keep long-running agent state durable?

Store sessions and workflow checkpoints in a database with backups, and version the stored format. Write state after each meaningful step, not only at the end of a run. Test a restore from a stored state before you rely on it.

## 125: How do you isolate tenants in a multi-tenant agent service?

Give each tenant separate sessions, separate storage keys and separate tool credentials. Check the tenant id on every tool call, not only on the request that starts the run. A bug that mixes tenants is a serious incident, so add tests that run two tenants at the same time.

## 126: How do you defend against prompt injection from tool output?

Treat anything a tool returns as untrusted data, and say so in the system message. Keep the tools that read untrusted text separate from tools that write or send data. Require human approval before actions that send data outside the system.

## 127: How do you keep tool selection accurate when an agent has many tools?

Large tool lists make the model choose badly and cost more tokens. Group tools by task, expose only the tools a step needs, and use clear names and descriptions. MCP servers help organize tools, but each one still adds schema to the prompt.

## 128: What is the status of A2A support in Agent Framework?

A2A is the agent-to-agent protocol for talking to agents across systems. At the 1.0 launch, Microsoft said A2A 1.0 support was coming soon, while MCP support was already available. Check the current release notes before designing an A2A integration.

## 129: How do you test agents whose output changes each run?

Assert on structure, not exact wording: the tool calls made, the fields in a JSON result, and whether a required phrase appears. Use replayed model responses for deterministic tests and a small set of live tests for quality. Score the live results with an eval rather than a single pass or fail check.

## 130: How do you handle streaming, cancellation and backpressure in a web app?

Stop reading the stream when the client disconnects, and cancel the agent task so no model call keeps running and billing. Send chunks at a rate the client can handle, and buffer only a small amount. Test a disconnect in the middle of a run.

## 131: How do you version tools and serialized sessions?

Add a version field to each tool's schema and to each stored session format, and keep the old readers until the old data is gone. A rename or a changed argument type breaks old sessions that refer to the tool. Migrate stored data in a separate job rather than during a request.

## 132: When is a multi-agent system worse than one agent with tools?

A multi-agent system adds model calls, latency and more places for errors. A single agent with good tools often does the job with less cost and more predictable behavior. Split into several agents only when roles need different instructions, models or permissions.

## 133: How does the Magentic pattern manage a task?

The manager keeps a task ledger with facts and a plan, and a progress ledger that it updates after each step. It picks the next agent from the progress ledger, checks whether the task is done, and replans if progress stalls. Human plan review can be added as a stop point before the work starts.

## 134: How would you set retry policies per step in a workflow?

Put the retry logic in each executor for calls to external services, with its own limit and backoff. Do not retry steps that already caused side effects unless the side effect is idempotent. Log each retry with the step id so you can see which step is flaky.

## 135: What causes memory growth in long agent processes?

Unbounded message history in sessions or teams is the most common cause, because every turn adds to the list. Caches that never expire and streams that are never closed also grow over time. Monitor the size of each session and close streams in a finally block.

## 136: How do you pick a termination strategy for long chats?

Combine a semantic stop, such as an approval word, with a hard turn limit and a time limit. Track which condition fired in the stop reason, so you can tune the prompts. A time limit is useful when the model is slow but still producing messages.

## 137: How do you link logs and traces to a user request?

Create a correlation id when the request arrives, and pass it to the session metadata and the span attributes. Include it in every log line the agents and tools write. Then a support engineer can find all the work for one request in one search.

## 138: How do you run code execution safely in an agent?

Run the code in a container with no network, a read-only file system where possible, a memory and time limit, and a non-root user. Remove the container after each run. Never run model-generated code in the same process as your service.

## 139: How do you balance latency and cost when running agents in parallel?

Parallel runs cut wall-clock time but add up token costs and can hit rate limits. Use parallel calls for independent subtasks, and keep the number of concurrent calls per provider account under its limit. Measure both latency and cost for a sample of real tasks before choosing the level of parallelism.

## 140: How does AutoGen Core serialize messages?

Messages must be serializable to move them between processes, because the distributed runtime sends them over the network. Keep messages to plain fields that can be encoded, such as strings, numbers and lists. Avoid live objects, such as open files or client connections, inside a message.

## 141: How do you expose an agent as a streaming HTTP service?

Wrap the agent in a route that creates or loads a session, calls `run` with `stream=True`, and writes each chunk as a server-sent event or a chunked response. Close the session when the stream ends, and store the final message in the session for the next request. Handle client disconnects as cancellations.

## 142: How do you use several model providers in one system?

Create a separate chat or model client for each provider and choose one per agent or per task. Add a fallback for when the main provider fails, but test that the fallback model still supports the tools and output format you use. Keep the provider choice in configuration, not in code.

## 143: How do you build an audit trail for tool calls?

Use middleware or a wrapper around each tool to record the tool name, arguments, result, time and the user or tenant. Store the record outside the agent process, and mask secrets and personal data before writing it. Make the audit log append only.

## 144: What makes a tool safe to retry?

An idempotent tool gives the same result when it runs twice with the same input. For example, a payment tool should accept an idempotency key, and a create-ticket tool should look for an existing ticket first. Without these, a retried run can charge a customer or send an email twice.

## 145: How do you assess the risk of migrating a large AutoGen 0.2 codebase?

Inventory the agents, tools, group chats and custom classes, and mark which ones use APIs that changed. Migrate one flow at a time, and keep the old and new versions running side by side with the same test inputs. Compare outputs and costs before cutting over.

## 146: How would you design a customer support triage system with human approval?

Use a router agent or a classifier to pick the category, then a workflow branch for each category with its own specialist agent and tools. Put a request_info step before any refund or account change, and checkpoint the workflow while it waits. Log each decision for audit, and test the branch for every category.

## 147: How would you build a research assistant that gathers sources and writes a report?

A Magentic style manager can plan the research and assign searches and reading to specialist agents. Store each source with its URL and date, and have the writer cite only sources in that store. Add an evaluation step that checks each claim against a source before the report is returned.

## 148: How would you design a code review pipeline with several reviewers?

Run a concurrent step where security, style and test reviewers read the same diff in parallel, then join their findings in an aggregator. A final agent merges the findings and removes duplicates. Limit the diff size per reviewer and use a stop rule for very large changes.

## 149: How would you model a handoff between specialist agents?

Give the current agent a tool or a structured output that names the next agent and passes a summary of the work so far. The receiving agent starts with that summary in its session, not the full history of the first agent. Keep the handoff rules in code or a workflow edge, so each path is visible and testable.

## 150: What should a team watch for in the Agent Framework roadmap?

Watch the distributed execution plan, A2A protocol support, the parity of the .NET and Python APIs, and the release notes for breaking changes to sessions and tools. Pin versions in production and read the changelog before every upgrade. Keep a small test suite that runs your main agent flows, so an upgrade shows its effects quickly.
