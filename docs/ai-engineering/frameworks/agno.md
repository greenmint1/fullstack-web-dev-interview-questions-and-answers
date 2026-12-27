# Agno Interview Questions and Answers

_Last updated: December 9, 2026_

Agno is a Python framework for building AI agents, teams of agents, and step-based workflows, plus a service layer called AgentOS that serves them over HTTP. This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target the Agno 2.x line (the version the current docs at docs.agno.com describe), and the code uses the `openai:` model string format and the `agno.*` import paths from that line.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Agno?](#1-what-is-agno)
- [2: How is Agno related to Phidata?](#2-how-is-agno-related-to-phidata)
- [3: How do you install Agno with OpenAI and SQLite support?](#3-how-do-you-install-agno-with-openai-and-sqlite-support)
- [4: What is an Agent in Agno?](#4-what-is-an-agent-in-agno)
- [5: How do you create a minimal agent and run it?](#5-how-do-you-create-a-minimal-agent-and-run-it)
- [6: What does the model string "openai:gpt-5.4" mean?](#6-what-does-the-model-string-openaigpt-54-mean)
- [7: What is the difference between run, arun, and print_response?](#7-what-is-the-difference-between-run-arun-and-print_response)
- [8: How do you get the text of an agent's reply?](#8-how-do-you-get-the-text-of-an-agents-reply)
- [9: What do instructions do in an agent?](#9-what-do-instructions-do-in-an-agent)
- [10: What is a tool in Agno?](#10-what-is-a-tool-in-agno)
- [11: How do you write a simple function tool?](#11-how-do-you-write-a-simple-function-tool)
- [12: What is a Toolkit?](#12-what-is-a-toolkit)
- [13: What is a Team in Agno?](#13-what-is-a-team-in-agno)
- [14: What is a Workflow in Agno?](#14-what-is-a-workflow-in-agno)
- [15: How do you pick between an agent, a team, and a workflow?](#15-how-do-you-pick-between-an-agent-a-team-and-a-workflow)
- [16: What is AgentOS?](#16-what-is-agentos)
- [17: What does markdown=True do on an agent?](#17-what-does-markdowntrue-do-on-an-agent)
- [18: What is a session in Agno?](#18-what-is-a-session-in-agno)
- [19: What is a session_id and how do you set it?](#19-what-is-a-session_id-and-how-do-you-set-it)
- [20: What is a user_id and why does it matter?](#20-what-is-a-user_id-and-why-does-it-matter)
- [21: What is output_schema?](#21-what-is-output_schema)
- [22: Why use Pydantic with output_schema?](#22-why-use-pydantic-with-output_schema)
- [23: How does Agno find the API key for a provider?](#23-how-does-agno-find-the-api-key-for-a-provider)
- [24: What is a Step in a workflow?](#24-what-is-a-step-in-a-workflow)
- [25: How do you stream an agent's response?](#25-how-do-you-stream-an-agents-response)
- [26: What is a database in Agno and what is it for?](#26-what-is-a-database-in-agno-and-what-is-it-for)
- [27: How do you add SQLite storage to an agent?](#27-how-do-you-add-sqlite-storage-to-an-agent)
- [28: What is knowledge in Agno?](#28-what-is-knowledge-in-agno)
- [29: What is memory in Agno?](#29-what-is-memory-in-agno)
- [30: What does add_history_to_context do?](#30-what-does-add_history_to_context-do)
- [31: What is num_history_runs?](#31-what-is-num_history_runs)
- [32: What is reasoning in Agno?](#32-what-is-reasoning-in-agno)
- [33: What is the Model Context Protocol (MCP) and how does Agno use it?](#33-what-is-the-model-context-protocol-mcp-and-how-does-agno-use-it)
- [34: What is a run in Agno?](#34-what-is-a-run-in-agno)
- [35: What information does a run response hold?](#35-what-information-does-a-run-response-hold)
- [36: Why does the name parameter matter?](#36-why-does-the-name-parameter-matter)
- [37: What is the role parameter on an agent?](#37-what-is-the-role-parameter-on-an-agent)
- [38: What is the difference between a tool and knowledge?](#38-what-is-the-difference-between-a-tool-and-knowledge)
- [39: What happens when the model calls a tool?](#39-what-happens-when-the-model-calls-a-tool)
- [40: Can an agent use several toolkits at once?](#40-can-an-agent-use-several-toolkits-at-once)
- [41: What does the instructions parameter accept?](#41-what-does-the-instructions-parameter-accept)
- [42: How do you run an agent from the command line for a quick test?](#42-how-do-you-run-an-agent-from-the-command-line-for-a-quick-test)
- [43: What are built-in toolkits?](#43-what-are-built-in-toolkits)
- [44: What does enable_agentic_memory do?](#44-what-does-enable_agentic_memory-do)
- [45: What is the AgentOS run endpoint?](#45-what-is-the-agentos-run-endpoint)
- [46: How do you check the API of a running AgentOS?](#46-how-do-you-check-the-api-of-a-running-agentos)
- [47: What does stream=true do on an AgentOS run?](#47-what-does-streamtrue-do-on-an-agentos-run)
- [48: What does background=true do on an AgentOS run?](#48-what-does-backgroundtrue-do-on-an-agentos-run)
- [49: What is the Agno Studio?](#49-what-is-the-agno-studio)
- [50: Where should the work of an Agno project start?](#50-where-should-the-work-of-an-agno-project-start)

### Moderate Questions (51-100)

- [51: How does a team leader decide which member to call?](#51-how-does-a-team-leader-decide-which-member-to-call)
- [52: What do the team modes mean?](#52-what-do-the-team-modes-mean)
- [53: When would you choose route mode over coordinate mode?](#53-when-would-you-choose-route-mode-over-coordinate-mode)
- [54: Why might a team answer get worse after adding members?](#54-why-might-a-team-answer-get-worse-after-adding-members)
- [55: How do you share a database between an agent and a team?](#55-how-do-you-share-a-database-between-an-agent-and-a-team)
- [56: What is the difference between Step with an agent and Step with a team?](#56-what-is-the-difference-between-step-with-an-agent-and-step-with-a-team)
- [57: How do you pass data from one workflow step to the next?](#57-how-do-you-pass-data-from-one-workflow-step-to-the-next)
- [58: What is a Parallel block in a workflow?](#58-what-is-a-parallel-block-in-a-workflow)
- [59: What do Loop, Condition, and Router do in a workflow?](#59-what-do-loop-condition-and-router-do-in-a-workflow)
- [60: How do you write a plain Python function as a workflow step?](#60-how-do-you-write-a-plain-python-function-as-a-workflow-step)
- [61: How do you pick a workflow over a team for a process?](#61-how-do-you-pick-a-workflow-over-a-team-for-a-process)
- [62: How do you connect a knowledge base to an agent?](#62-how-do-you-connect-a-knowledge-base-to-an-agent)
- [63: What does chunking do in knowledge loading?](#63-what-does-chunking-do-in-knowledge-loading)
- [64: What is an embedder and why does the choice matter?](#64-what-is-an-embedder-and-why-does-the-choice-matter)
- [65: How does search_knowledge differ from always adding knowledge to the prompt?](#65-how-does-search_knowledge-differ-from-always-adding-knowledge-to-the-prompt)
- [66: How do you add memory so an agent remembers user preferences?](#66-how-do-you-add-memory-so-an-agent-remembers-user-preferences)
- [67: How is memory different from session history?](#67-how-is-memory-different-from-session-history)
- [68: What is a good way to limit prompt size on long chats?](#68-what-is-a-good-way-to-limit-prompt-size-on-long-chats)
- [69: How do you enable reasoning on an agent and when is it worth it?](#69-how-do-you-enable-reasoning-on-an-agent-and-when-is-it-worth-it)
- [70: How do you connect an agent to an MCP server over stdio?](#70-how-do-you-connect-an-agent-to-an-mcp-server-over-stdio)
- [71: What is the difference between stdio and HTTP transports for MCP?](#71-what-is-the-difference-between-stdio-and-http-transports-for-mcp)
- [72: Why should you be careful with MCP tools from unknown servers?](#72-why-should-you-be-careful-with-mcp-tools-from-unknown-servers)
- [73: How do you run an Agno agent inside a FastAPI app of your own?](#73-how-do-you-run-an-agno-agent-inside-a-fastapi-app-of-your-own)
- [74: How do you expose agents with AgentOS?](#74-how-do-you-expose-agents-with-agentos)
- [75: How do you add a custom route to an AgentOS app?](#75-how-do-you-add-a-custom-route-to-an-agentos-app)
- [76: How do you choose a database for production AgentOS?](#76-how-do-you-choose-a-database-for-production-agentos)
- [77: How do you point an agent at PostgreSQL?](#77-how-do-you-point-an-agent-at-postgresql)
- [78: What does AgentOS mean for database migrations?](#78-what-does-agentos-mean-for-database-migrations)
- [79: How do you test an agent without calling a real model?](#79-how-do-you-test-an-agent-without-calling-a-real-model)
- [80: What are evals in Agno and why use them?](#80-what-are-evals-in-agno-and-why-use-them)
- [81: How do you read traces for an agent run?](#81-how-do-you-read-traces-for-an-agent-run)
- [82: How do you limit the cost of an agent?](#82-how-do-you-limit-the-cost-of-an-agent)
- [83: How do you handle a tool that raises an exception?](#83-how-do-you-handle-a-tool-that-raises-an-exception)
- [84: What is an approval in AgentOS?](#84-what-is-an-approval-in-agentos)
- [85: How do you make a tool require confirmation before it runs?](#85-how-do-you-make-a-tool-require-confirmation-before-it-runs)
- [86: How do you use a model other than OpenAI?](#86-how-do-you-use-a-model-other-than-openai)
- [87: Why do you pass a fixed seed or temperature in some agent setups?](#87-why-do-you-pass-a-fixed-seed-or-temperature-in-some-agent-setups)
- [88: How do you make an agent answer in a specific language or format?](#88-how-do-you-make-an-agent-answer-in-a-specific-language-or-format)
- [89: How do you stop an agent from answering off-topic questions?](#89-how-do-you-stop-an-agent-from-answering-off-topic-questions)
- [90: How do you retry a failed model call?](#90-how-do-you-retry-a-failed-model-call)
- [91: What is the difference between run and arun in a web server?](#91-what-is-the-difference-between-run-and-arun-in-a-web-server)
- [92: How do you run several agents at once in Python?](#92-how-do-you-run-several-agents-at-once-in-python)
- [93: How do you keep an agent's output consistent across a team of several users?](#93-how-do-you-keep-an-agents-output-consistent-across-a-team-of-several-users)
- [94: How do you deploy an AgentOS app with Docker?](#94-how-do-you-deploy-an-agentos-app-with-docker)
- [95: How many uvicorn workers should you run for AgentOS?](#95-how-many-uvicorn-workers-should-you-run-for-agentos)
- [96: What do you need to configure for multi-user production?](#96-what-do-you-need-to-configure-for-multi-user-production)
- [97: How do you version agents in production?](#97-how-do-you-version-agents-in-production)
- [98: How do you debug an agent that gives a wrong answer?](#98-how-do-you-debug-an-agent-that-gives-a-wrong-answer)
- [99: How do you debug a tool call that the model never makes?](#99-how-do-you-debug-a-tool-call-that-the-model-never-makes)
- [100: What should you check when a team takes too long?](#100-what-should-you-check-when-a-team-takes-too-long)

### Advanced Questions (101-150)

- [101: How does Agno's run loop work internally?](#101-how-does-agnos-run-loop-work-internally)
- [102: Why does the order of the context matter to the model?](#102-why-does-the-order-of-the-context-matter-to-the-model)
- [103: How would you design a multi-tenant agent service on AgentOS?](#103-how-would-you-design-a-multi-tenant-agent-service-on-agentos)
- [104: How do you isolate knowledge between tenants?](#104-how-do-you-isolate-knowledge-between-tenants)
- [105: What is the risk of prompt injection through tool output?](#105-what-is-the-risk-of-prompt-injection-through-tool-output)
- [106: How do you defend against excessive tool use?](#106-how-do-you-defend-against-excessive-tool-use)
- [107: How do you handle long-running runs in a request-response API?](#107-how-do-you-handle-long-running-runs-in-a-request-response-api)
- [108: What are the trade-offs of storing memories automatically?](#108-what-are-the-trade-offs-of-storing-memories-automatically)
- [109: How do you measure latency for an agent call?](#109-how-do-you-measure-latency-for-an-agent-call)
- [110: How should you read Agno's published performance claims?](#110-how-should-you-read-agnos-published-performance-claims)
- [111: Does framework overhead matter for agents?](#111-does-framework-overhead-matter-for-agents)
- [112: Why reuse agent objects instead of creating one per request?](#112-why-reuse-agent-objects-instead-of-creating-one-per-request)
- [113: How do you scale an Agno service horizontally?](#113-how-do-you-scale-an-agno-service-horizontally)
- [114: What are the concurrency limits of SQLite with AgentOS?](#114-what-are-the-concurrency-limits-of-sqlite-with-agentos)
- [115: How do you pool database connections for Postgres?](#115-how-do-you-pool-database-connections-for-postgres)
- [116: How does Agno decide what to keep in the session history?](#116-how-does-agno-decide-what-to-keep-in-the-session-history)
- [117: How do team members share context with each other?](#117-how-do-team-members-share-context-with-each-other)
- [118: What are the failure modes of a team?](#118-what-are-the-failure-modes-of-a-team)
- [119: When should you use a workflow with a team step instead of a team alone?](#119-when-should-you-use-a-workflow-with-a-team-step-instead-of-a-team-alone)
- [120: How do you make a workflow idempotent?](#120-how-do-you-make-a-workflow-idempotent)
- [121: How do you design a reliable human approval step?](#121-how-do-you-design-a-reliable-human-approval-step)
- [122: How do you evaluate an agent that uses tools?](#122-how-do-you-evaluate-an-agent-that-uses-tools)
- [123: How do you handle model version changes?](#123-how-do-you-handle-model-version-changes)
- [124: What are the security risks of exposing an agent over MCP?](#124-what-are-the-security-risks-of-exposing-an-agent-over-mcp)
- [125: How does Agno compare with LangGraph or CrewAI for complex flows?](#125-how-does-agno-compare-with-langgraph-or-crewai-for-complex-flows)
- [126: How would you design a customer support system with Agno?](#126-how-would-you-design-a-customer-support-system-with-agno)
- [127: How would you build a research assistant that cites sources?](#127-how-would-you-build-a-research-assistant-that-cites-sources)
- [128: How would you add an agent to an existing FastAPI service?](#128-how-would-you-add-an-agent-to-an-existing-fastapi-service)
- [129: How would you handle a document ingestion pipeline for knowledge?](#129-how-would-you-handle-a-document-ingestion-pipeline-for-knowledge)
- [130: How do you migrate from Phidata to Agno?](#130-how-do-you-migrate-from-phidata-to-agno)
- [131: How do you stop a run that is going in the wrong direction?](#131-how-do-you-stop-a-run-that-is-going-in-the-wrong-direction)
- [132: How do you audit what an agent did for a user?](#132-how-do-you-audit-what-an-agent-did-for-a-user)
- [133: How do you keep prompts under version control?](#133-how-do-you-keep-prompts-under-version-control)
- [134: What makes a good instruction set for a long-lived agent?](#134-what-makes-a-good-instruction-set-for-a-long-lived-agent)
- [135: How do you handle structured output that fails validation?](#135-how-do-you-handle-structured-output-that-fails-validation)
- [136: What is the cost of storing every run in the database?](#136-what-is-the-cost-of-storing-every-run-in-the-database)
- [137: How do you give an agent access to a private API safely?](#137-how-do-you-give-an-agent-access-to-a-private-api-safely)
- [138: How do you handle time-sensitive questions in an agent?](#138-how-do-you-handle-time-sensitive-questions-in-an-agent)
- [139: How do you control the cost of multi-agent runs?](#139-how-do-you-control-the-cost-of-multi-agent-runs)
- [140: How do you test a workflow end to end?](#140-how-do-you-test-a-workflow-end-to-end)
- [141: What should you consider when AgentOS runs behind a reverse proxy?](#141-what-should-you-consider-when-agentos-runs-behind-a-reverse-proxy)
- [142: Why might SSE streaming stop working behind a proxy?](#142-why-might-sse-streaming-stop-working-behind-a-proxy)
- [143: How do you handle an agent that must answer within a strict SLA?](#143-how-do-you-handle-an-agent-that-must-answer-within-a-strict-sla)
- [144: How would you split a large agent into smaller ones?](#144-how-would-you-split-a-large-agent-into-smaller-ones)
- [145: What are the risks of letting a team decide its own plan?](#145-what-are-the-risks-of-letting-a-team-decide-its-own-plan)
- [146: How do you handle schema changes in tool arguments?](#146-how-do-you-handle-schema-changes-in-tool-arguments)
- [147: How would you monitor an AgentOS deployment in production?](#147-how-would-you-monitor-an-agentos-deployment-in-production)
- [148: How do you decide between a knowledge base and fine-tuning?](#148-how-do-you-decide-between-a-knowledge-base-and-fine-tuning)
- [149: What is the biggest mistake teams make with agent frameworks?](#149-what-is-the-biggest-mistake-teams-make-with-agent-frameworks)
- [150: If you were to review an Agno codebase for production readiness, what would you check first?](#150-if-you-were-to-review-an-agno-codebase-for-production-readiness-what-would-you-check-first)

---

# Easy Questions (1-50)

## 1: What is Agno?

Agno is an open source Python framework for building AI agents. It gives you classes for agents, teams, and workflows, along with tools, memory, knowledge, storage, and a service layer called AgentOS. You write plain Python, and Agno handles the model calls and the tool-calling loop.

## 2: How is Agno related to Phidata?

Agno is the new name for the project that was called Phidata. Older code may still import from the `phi` package or use Phidata names, and those are legacy. New projects should install the `agno` package and import from `agno.*`.

## 3: How do you install Agno with OpenAI and SQLite support?

Use pip or uv with extras for the provider and the database you plan to use:

```bash
uv pip install -U "agno[openai,sqlite]"
export OPENAI_API_KEY="your_openai_api_key"
```

The extras pull in the client libraries for those integrations. You can leave out the extras you do not use.

## 4: What is an Agent in Agno?

An Agent is an object that wraps a language model with instructions, optional tools, and optional storage. When you call it with a message, it sends the message to the model, runs any tools the model asks for, and returns the final reply. It is the basic unit you build everything else from.

## 5: How do you create a minimal agent and run it?

```python
from agno.agent import Agent

agent = Agent(
    name="Greeter",
    model="openai:gpt-5.4",
    instructions="Reply in one short sentence.",
)

agent.print_response("Say hello to the team.")
```

`print_response` prints the answer to the terminal, which makes it handy while developing.

## 6: What does the model string "openai:gpt-5.4" mean?

The text before the colon is the provider, and the text after it is the model ID. Agno resolves the string to a model class for that provider. You can also pass a model class instance from the model modules when you need to set options such as temperature or a custom base URL.

## 7: What is the difference between run, arun, and print_response?

`run` is the synchronous call that returns a response object. `arun` is the async version, and you await it inside an `async` function. `print_response` runs the agent and prints the output to the console, so it suits quick checks but not production code.

## 8: How do you get the text of an agent's reply?

Call `run` and read the `content` attribute of the response:

```python
response = agent.run("What is 2 + 2?")
print(response.content)
```

The response object also carries extra fields such as the run ID and the session ID.

## 9: What do instructions do in an agent?

Instructions are the standing guidance the model gets on every run. Use them to set the role, tone, output rules, and limits, for example "Only answer questions about billing." They are sent with each request, so keep them focused.

## 10: What is a tool in Agno?

A tool is a capability the model can call during a run, such as searching the web, reading a file, or querying an API. You pass tools in the `tools` list. The model decides when to call a tool based on the tool's name and description, and Agno runs the Python code and sends the result back to the model.

## 11: How do you write a simple function tool?

Write a regular Python function with type hints and a docstring. The docstring tells the model what the tool does:

```python
from agno.agent import Agent


def get_order_status(order_id: str) -> str:
    """Return the shipping status for an order ID."""
    statuses = {"A100": "shipped", "A101": "processing"}
    return statuses.get(order_id, "not found")


agent = Agent(
    model="openai:gpt-5.4",
    tools=[get_order_status],
    instructions="Help customers check their orders.",
)
agent.print_response("Where is order A100?")
```

## 12: What is a Toolkit?

A Toolkit is a class that groups related tools. You subclass `agno.tools.Toolkit` and register each method in its constructor, so you can pass the whole group in one entry of the `tools` list. Built-in integrations, such as finance and web search helpers, are shipped as toolkits.

## 13: What is a Team in Agno?

A Team is a group of agents that work on one request together. The team has its own model and instructions, and it delegates parts of the task to its members. Each member is an Agent with a name and a role, so the team leader knows what each one is good at.

## 14: What is a Workflow in Agno?

A Workflow is a deterministic sequence of steps. Each step can be an agent, a team, or a plain Python function. Unlike a team, the order of the steps is fixed in code, so you know which step runs when. Workflows suit pipelines such as "research, then draft, then review."

## 15: How do you pick between an agent, a team, and a workflow?

Use an agent for an open-ended task that one model can handle with a few tools. Use a team when the task needs several viewpoints or routing between specialists. Use a workflow when the process has clear, fixed stages. Starting with a single agent is usually the simplest choice.

## 16: What is AgentOS?

AgentOS is the service layer in Agno. You register your agents, teams, and workflows with it, and it builds a FastAPI application that exposes them as REST endpoints. It also provides routes for sessions, memory, knowledge, traces, evaluations, and approvals.

## 17: What does markdown=True do on an agent?

It tells the model to format its reply in Markdown, and it lets the terminal output render headings, lists, and code blocks in `print_response`. It affects the output style only, not how the agent runs.

## 18: What is a session in Agno?

A session is a conversation that can span several runs. Each run is one request and reply, and the runs that share a session ID form one conversation. Sessions are stored in the database when you configure one, so a later run with the same `session_id` can pick up the earlier context.

## 19: What is a session_id and how do you set it?

The `session_id` is a string that groups runs into one conversation. You can pass your own ID to `run`, or let Agno generate one and reuse it from the response:

```python
first = agent.run("My name is Dana.", session_id="chat-42")
second = agent.run("What is my name?", session_id="chat-42")
```

Use a stable ID per user conversation, such as a chat thread ID from your app.

## 20: What is a user_id and why does it matter?

The `user_id` identifies the person the agent is talking to. Agno uses it to scope memories and stored data, so one user's facts do not leak into another user's answers. Always pass it when your app serves more than one person.

## 21: What is output_schema?

`output_schema` tells the agent to return a structured object instead of free text. You set it to a Pydantic model, and the response holds a validated instance:

```python
from pydantic import BaseModel
from agno.agent import Agent


class Ticket(BaseModel):
    title: str
    priority: str


agent = Agent(model="openai:gpt-5.4", output_schema=Ticket)
ticket = agent.run("Bug: login page crashes on Safari.").content
print(ticket.priority)
```

## 22: Why use Pydantic with output_schema?

Pydantic checks the model's output against field names and types, so your code gets typed data instead of strings to parse. If the output does not match, you can handle the error in one place. It also documents the shape of the result for teammates.

## 23: How does Agno find the API key for a provider?

Most provider integrations read a standard environment variable, such as `OPENAI_API_KEY` for OpenAI. You can also pass the key directly to the model class. Keep keys in environment variables or a secret manager, not in source code.

## 24: What is a Step in a workflow?

A Step is one unit of work in a Workflow. You give it a name and point it at an agent, a team, or a Python function. The workflow runs the steps in the order you listed them and passes each step's output on to the next one.

## 25: How do you stream an agent's response?

Pass `stream=True` to `run`, and iterate over the events it returns. Streaming shows partial output as the model produces it, which helps with chat UIs:

```python
for chunk in agent.run("Write a haiku about rain.", stream=True):
    print(chunk.content, end="")
```

Each chunk is an event object, so read the `content` field only from events that carry text.

## 26: What is a database in Agno and what is it for?

A database, set with the `db` parameter, stores data that must survive between runs. That includes session history, user memories, and run records. Without a database, the agent keeps no state after the process ends.

## 27: How do you add SQLite storage to an agent?

Import `SqliteDb` from `agno.db.sqlite` and pass it to the agent:

```python
from agno.agent import Agent
from agno.db.sqlite import SqliteDb

db = SqliteDb(db_file="tmp/agent.db")
agent = Agent(
    model="openai:gpt-5.4",
    db=db,
    add_history_to_context=True,
)
```

SQLite is a good fit for local development and single-process demos.

## 28: What is knowledge in Agno?

Knowledge is a store of documents that the agent can search during a run. You load files or URLs, Agno splits them into chunks and embeds them, and the agent gets the relevant chunks as context. This is Agno's built-in retrieval-augmented generation (RAG) support.

## 29: What is memory in Agno?

Memory holds facts about a user that the agent keeps across sessions, such as a preferred language or a project name. Agno can save these memories automatically when you enable agentic memory, and it reads them back on later runs. Memory is stored in the database you configure.

## 30: What does add_history_to_context do?

It adds the earlier messages of the current session to the prompt on each run, so the model can refer back to them. Pair it with `num_history_runs` to cap how many past runs are included. Without it, each run starts with only the new message and the instructions.

## 31: What is num_history_runs?

It sets how many previous runs from the session are added to the context. A value of 3 means the model sees the last three exchanges. Lower values save tokens and cost, and higher values give more context.

## 32: What is reasoning in Agno?

Reasoning is a feature that lets the agent think through a problem in steps before it answers. You turn it on with the `reasoning` parameter on the agent. It can help with multi-step questions, at the cost of extra tokens and latency.

## 33: What is the Model Context Protocol (MCP) and how does Agno use it?

MCP is an open protocol that lets AI apps connect to external tool servers in a standard way. Agno can connect to an MCP server and expose its tools to an agent, using the MCP tools class in `agno.tools.mcp`. This lets you reuse tools built for other MCP clients.

## 34: What is a run in Agno?

A run is one call to an agent, team, or workflow, from the user message to the final reply. It has its own run ID and records the messages and any tool calls. A session groups several runs together.

## 35: What information does a run response hold?

Besides `content`, the response holds identifiers such as the run ID and the session ID, the message list, the tool calls made, and usage metrics such as token counts. You can use these for logging, billing, and debugging.

## 36: Why does the name parameter matter?

The name identifies the agent in logs, traces, and team delegation. In a team, the leader refers to members by name, and in AgentOS each agent is exposed under an ID that is derived from it. Pick short, clear names that match the job.

## 37: What is the role parameter on an agent?

The role is a short description of what the agent does. It matters most inside a team, where the leader reads each member's role to decide who should handle a sub-task. For example, `role="Make the case FOR investing."` tells the leader what that member is for.

## 38: What is the difference between a tool and knowledge?

A tool lets the model take an action or fetch live data, such as calling an API. Knowledge is a stored set of documents that the agent searches. Use tools for actions and current data, and knowledge for reference material you load ahead of time.

## 39: What happens when the model calls a tool?

The model returns a tool call with a name and arguments instead of text. Agno matches the name to a registered function, runs it with the arguments, and sends the result back to the model. The model then continues, and this loop repeats until it returns a final answer.

## 40: Can an agent use several toolkits at once?

Yes. Put several tools or toolkits in the `tools` list. The model sees all of them and chooses which to call. Keep the list short and the descriptions clear, because the model has to pick between them.

## 41: What does the instructions parameter accept?

It accepts a string for a single block of guidance. Agno also accepts a list of strings, which it joins into separate lines in the prompt. Use a list when the rules are easier to read as separate items.

## 42: How do you run an agent from the command line for a quick test?

Use `print_response` in a small script and run it with Python:

```bash
python agent_test.py
```

This is the fastest way to check prompts and tools before you wire the agent into an app or AgentOS.

## 43: What are built-in toolkits?

Agno ships with toolkits for common jobs, such as web search, finance data, and file or shell access. You import the one you need from `agno.tools.<name>` and pass its class in the `tools` list. Check the tools reference for the exact class names in your version.

## 44: What does enable_agentic_memory do?

It gives the agent a memory tool, so the model decides when to save a fact about the user and when to look one up. The saved facts go to the database. It differs from plain history, which only replays earlier messages.

## 45: What is the AgentOS run endpoint?

AgentOS exposes a run route for each agent, such as `POST /agents/{agent_id}/runs`. The request is a form with a message, a user ID, a session ID, and a stream flag. You can call it from any HTTP client, including the frontend of your app.

## 46: How do you check the API of a running AgentOS?

Open `/docs` in a browser to see the interactive Swagger UI. The raw OpenAPI spec is at `/openapi.json`. Both come from the FastAPI app that AgentOS builds, so they reflect the routes that are registered.

## 47: What does stream=true do on an AgentOS run?

It makes the endpoint return Server-Sent Events (SSE), so the client gets the reply as it is generated. Without it, the endpoint returns the full reply in one response. Streaming is the usual choice for chat UIs.

## 48: What does background=true do on an AgentOS run?

With `stream=false` and `background=true`, the endpoint starts the run and returns `202 Accepted` with the run ID and session ID right away. The client can then poll for the result. This needs a configured database, because the result has to be stored somewhere.

## 49: What is the Agno Studio?

Studio is a visual editor in AgentOS for building, changing, and versioning agents, teams, and workflows without writing all the configuration by hand. It is useful for product and ops teammates who want to adjust prompts and settings. Code-first teams can use the same objects directly in Python.

## 50: Where should the work of an Agno project start?

Start with one agent that has clear instructions and one or two tools, and run it with `print_response` until the answers are right. Then add a database for history, and move the agent into AgentOS when other services need to call it. Add teams or workflows only when one agent is no longer enough.

# Moderate Questions (51-100)

## 51: How does a team leader decide which member to call?

The team has its own model, which reads the message, the team instructions, and each member's name and role. It then picks a member or several members to do the sub-tasks. Clear roles make this choice more reliable, so write each member's role as a specific job, not a general label.

## 52: What do the team modes mean?

Current Agno 2.x releases let a team run in different modes. In `coordinate` mode the leader plans and delegates, then writes the final answer. In `route` mode the leader sends the request to one member and returns that reply. In `broadcast` mode every member gets the same request. Check the team reference for the exact mode names in your version before you rely on them.

```python
from agno.agent import Agent
from agno.team import Team

support = Agent(name="Support", role="Answer product how-to questions.", model="openai:gpt-5.4")
billing = Agent(name="Billing", role="Answer invoice and refund questions.", model="openai:gpt-5.4")

team = Team(
    name="Helpdesk",
    mode="route",
    members=[support, billing],
    model="openai:gpt-5.4",
)
```

## 53: When would you choose route mode over coordinate mode?

Use route mode when each request belongs to exactly one specialist and you do not need a combined answer. It is cheaper, since only one member runs, and it is easier to debug. Coordinate mode costs more because the leader runs a planning step and writes a summary.

## 54: Why might a team answer get worse after adding members?

Each extra member adds its own tool list and instructions to the context the leader reads. Overlapping roles make the leader choose badly, and it may call members that add noise. Keep roles narrow and remove members that are rarely used.

## 55: How do you share a database between an agent and a team?

Create one database object and pass the same instance to the team and to its members. Shared storage lets the team and its members read the same session and memory tables. Keep the session IDs consistent so the history lines up.

## 56: What is the difference between Step with an agent and Step with a team?

A Step with an agent runs one agent on the step input. A Step with a team runs the team as a single unit, so the team's own delegation happens inside that one step. Use an agent step for a fixed task and a team step when the step itself needs several agents to debate or split the work.

## 57: How do you pass data from one workflow step to the next?

Each step's output becomes the input of the following step in the default sequence. For a plain Python function step, return the value you want to pass on. Keep the data types simple, such as strings or Pydantic models, so the next step can read them reliably.

## 58: What is a Parallel block in a workflow?

A `Parallel` block runs several steps at the same time and then collects their outputs. It suits independent work, such as fetching data from two sources. Make sure the steps do not write to the same resource, because they run at the same time.

## 59: What do Loop, Condition, and Router do in a workflow?

They control the flow between steps. `Loop` repeats a set of steps until a stop condition is met, which is useful for draft and review cycles. `Condition` runs a step only when a check passes, and `Router` picks one branch of steps based on the input. They are imported from `agno.workflow`.

## 60: How do you write a plain Python function as a workflow step?

Wrap a function in a `Step`, or pass the function where a step is expected. The function takes the step input and returns the output. This is the right choice when the logic is plain code, such as a database lookup or a validation rule, and no model call is needed.

## 61: How do you pick a workflow over a team for a process?

Use a workflow when the order of the stages is known in advance, and each stage has a clear input and output. Use a team when the leader must decide at run time who does what. Workflows are easier to test and audit, while teams are more flexible.

## 62: How do you connect a knowledge base to an agent?

Create a `Knowledge` object with a vector database and an embedder, load your documents into it, and pass it to the agent's `knowledge` parameter. The agent then searches the store during a run. Check the knowledge reference for the loader and vector database classes that match your version.

## 63: What does chunking do in knowledge loading?

Chunking splits a long document into smaller pieces before embedding. Small chunks make the search more precise, but they can lose context. Large chunks keep more context but may bring in noise. Test a few chunk sizes on real questions and keep the one that returns the right passages.

## 64: What is an embedder and why does the choice matter?

An embedder turns text into a vector of numbers, and the vector database uses those vectors to find passages similar to a question. The embedding model sets the quality of search. If you change the embedder later, you must re-embed the stored documents, because old vectors do not match the new ones.

## 65: How does search_knowledge differ from always adding knowledge to the prompt?

With the default approach the agent calls a search function when it needs facts, and only the matched chunks go into the context. Adding everything to the prompt costs more tokens and can drown the model. Check the knowledge options in your version for how retrieval is triggered.

## 66: How do you add memory so an agent remembers user preferences?

Give the agent a database and turn on agentic memory with `enable_agentic_memory=True`. Always pass a `user_id` on each run, because memories are saved per user. Then test with two user IDs to confirm the facts stay separate.

## 67: How is memory different from session history?

Session history replays the messages of one conversation. Memory stores facts about the user that can be used in any session. History is cheap to reason about but grows with each run, while memory is a curated set of facts that the agent can search.

## 68: What is a good way to limit prompt size on long chats?

Set `num_history_runs` to a small number, keep instructions short, and move long reference text into knowledge instead of the prompt. You can also summarize old turns in your app. Track the token counts in the run metrics to see where the cost goes.

## 69: How do you enable reasoning on an agent and when is it worth it?

Set the `reasoning` parameter on the agent, then test the agent on a problem that needs several steps, such as a multi-part calculation. Reasoning costs extra tokens and time, so turn it on only for tasks where the answer quality improves. Simple lookups do not need it.

## 70: How do you connect an agent to an MCP server over stdio?

Start the server as a subprocess with a command, wrap it in the MCP tools class from `agno.tools.mcp`, and pass it to the agent's tools. The tools are read from the server at run time, so the server must be installed on the machine that runs the agent.

```python
from agno.agent import Agent
from agno.tools.mcp import MCPTools


async def main():
    async with MCPTools(command="npx -y @modelcontextprotocol/server-filesystem ./data") as mcp:
        agent = Agent(model="openai:gpt-5.4", tools=[mcp])
        await agent.aprint_response("List the files in the data folder.")
```

Run `main` with `asyncio.run(main())`. The async context manager opens and closes the server connection for you.

## 71: What is the difference between stdio and HTTP transports for MCP?

Stdio runs the MCP server as a local child process and talks over standard input and output, which suits local tools. An HTTP transport connects to a server running elsewhere over the network, which suits shared services. Pick the transport the server offers, and add authentication for any remote server.

## 72: Why should you be careful with MCP tools from unknown servers?

An MCP server can expose tools that read files, send requests, or change data. The model may call them based on text in the user's message or in a document it reads, which is a prompt injection risk. Only connect trusted servers, limit the tools you expose, and log tool calls.

## 73: How do you run an Agno agent inside a FastAPI app of your own?

Create the agent once at module load, then call `arun` inside your route handler and return `response.content`. Keep the agent object shared, and use the session and user IDs from the request to scope each call. This works well when you want your own routes instead of the AgentOS routes.

## 74: How do you expose agents with AgentOS?

Import `AgentOS` from `agno.os`, pass your agents, teams, and workflows to it, and call `get_app()` to get the FastAPI application. Run that app with uvicorn or another ASGI server. Your agents then get the built-in REST routes.

```python
from agno.agent import Agent
from agno.os import AgentOS

support = Agent(id="support", name="Support", model="openai:gpt-5.4")
agent_os = AgentOS(agents=[support])
app = agent_os.get_app()
```

Save this as `main.py` and start it with `uvicorn main:app --port 7777`.

## 75: How do you add a custom route to an AgentOS app?

Get the app with `get_app()` and use the normal FastAPI decorators on it. The route can call one of your agents with `arun`. For webhooks, verify the sender's signature before you process the body, because the route is public unless you protect it.

## 76: How do you choose a database for production AgentOS?

SQLite is fine for a single process on one machine. For several workers or containers, use a server database such as PostgreSQL, which Agno supports through `PostgresDb` in `agno.db.postgres`. Pick the database that your team can back up, monitor, and scale, and keep the connection string in an environment variable.

## 77: How do you point an agent at PostgreSQL?

Install the Postgres extra, create a `PostgresDb` with the connection URL, and pass it as `db`. The URL should come from an environment variable such as `DATABASE_URL`. Run the database migrations before the first deploy, so the tables exist when the app starts.

## 78: What does AgentOS mean for database migrations?

AgentOS exposes a database migrations area in its API, so you can check and update the schema that Agno uses. Treat schema changes as deployments: run them in a controlled step, and do not let every container migrate at once. Test the migration on a copy of the data first.

## 79: How do you test an agent without calling a real model?

Put the agent's business logic in plain functions and test those directly with pytest. For the agent itself, keep one or two small integration tests that hit a cheap model, and check the output with simple assertions or an eval. Pinning the model and the prompt keeps the tests stable.

## 80: What are evals in Agno and why use them?

Evals are repeatable checks that score agent output against expected results, such as accuracy, reliability, or latency. They catch regressions when you change a prompt, a tool, or a model. AgentOS has an evals area for running and storing these checks, so you can track scores over time.

## 81: How do you read traces for an agent run?

AgentOS records traces of runs, including the model calls, tool calls, and timings. Use the traces routes or the UI to see where a slow run spent its time. Trace data helps you find the tool that fails often or the prompt that causes long replies.

## 82: How do you limit the cost of an agent?

Pick a smaller model for simple steps, keep the instructions and history short, and cap how many runs of history you send. Use knowledge search instead of large prompts, and watch the token usage in the run metrics. Put a hard budget on the calling service so a bad loop cannot run up the bill.

## 83: How do you handle a tool that raises an exception?

Catch expected errors inside the tool and return a short message the model can read, such as "order not found." An uncaught exception stops the run for the caller, which is often not what you want for a recoverable problem. Log the full error on your side and return only what the model needs to recover.

## 84: What is an approval in AgentOS?

Approvals let a run pause and wait for a human to accept or reject a sensitive action, such as a refund or a delete. AgentOS has an approvals area in its API to list and resolve those requests. Use this for actions with real-world effects, not for every tool call.

## 85: How do you make a tool require confirmation before it runs?

Mark the tool for human approval in your version of the tools API, then let the approval flow decide whether the call goes ahead. Keep the tool's arguments in the request so the approver sees exactly what will happen. Check the approvals reference for the setting name in your release.

## 86: How do you use a model other than OpenAI?

Change the model string or pass a model class from the provider's module, for example `anthropic:` or another provider prefix that your version supports. Install the matching extra, set its API key, and run your tests again, because tool calling and output quality differ by model.

## 87: Why do you pass a fixed seed or temperature in some agent setups?

A lower temperature makes replies more repeatable, which helps tests and structured output. Set it on the model class, since it is a model setting, not an agent setting. Remember that even low temperature does not guarantee the same answer every time.

## 88: How do you make an agent answer in a specific language or format?

Put the rule in the instructions, and add an `output_schema` when the format must be machine readable. For language, state the target language and any fallback rule. Test with input in other languages to see if the rule holds.

## 89: How do you stop an agent from answering off-topic questions?

Write a clear scope in the instructions, such as which topics are allowed and what to say otherwise. Add a check in your app before or after the run for stricter rules. Instructions alone are a soft control, so do not rely on them for security decisions.

## 90: How do you retry a failed model call?

Agno has retry settings on agents for transient errors, and you can also wrap the call in your own code with backoff. Retry only errors that are safe to repeat, such as rate limits and timeouts. Log each attempt so you can see how often the provider fails.

## 91: What is the difference between run and arun in a web server?

`run` blocks the thread until the model returns, which holds one worker for the whole call. `arun` yields control while it waits, so an async server can handle many requests at once. Use `arun` in async frameworks such as FastAPI, and do not mix blocking calls into async routes.

## 92: How do you run several agents at once in Python?

Use `asyncio.gather` with the `arun` calls of each agent. This runs them concurrently and waits for all results. Handle exceptions per task, so one failing agent does not hide the other results.

```python
import asyncio


async def ask_both(question: str):
    fast, careful = await asyncio.gather(
        fast_agent.arun(question),
        careful_agent.arun(question),
    )
    return fast.content, careful.content
```

## 93: How do you keep an agent's output consistent across a team of several users?

Pass the right `user_id` and `session_id` for every request, and never share an agent's mutable state between users. Keep per-request data in the run input or the session, not in a global variable. Write a test that runs two users in parallel and checks that their answers do not mix.

## 94: How do you deploy an AgentOS app with Docker?

Build an image with the Python dependencies and the app module, expose the port, and start the server with uvicorn. Read the database URL and API keys from environment variables at run time. Add a health check route and run one container per process model you have tested.

## 95: How many uvicorn workers should you run for AgentOS?

Each worker is a separate process with its own agent objects and connection pool. Start with one or two workers and measure latency and memory under load. Remember that a database like SQLite does not handle many writers, so use Postgres before you scale out.

## 96: What do you need to configure for multi-user production?

You need a real database, a `user_id` on every request, authentication in front of the AgentOS routes, and a policy for how long you keep sessions and memories. Add rate limits per user and log the run IDs so support can trace problems. Check the security docs for the AgentOS auth options in your version.

## 97: How do you version agents in production?

Keep the agent definitions in source control, tag each release, and record the model and prompt version in the run metadata. Use Studio or your own config to roll back a prompt change without a code deploy. Compare evals between versions before you move traffic.

## 98: How do you debug an agent that gives a wrong answer?

Open the run trace and check three things in order: the messages sent to the model, the tool calls and their results, and the final reply. Most wrong answers come from missing context or a bad tool result, not from the model alone. Reproduce the run with the same input and fix the cause you find.

## 99: How do you debug a tool call that the model never makes?

First check that the tool is in the `tools` list and that its name and docstring describe the job clearly. Then look at the instructions, since they may tell the model to answer without tools. Run a small test that asks for the exact action to confirm the model can see the tool.

## 100: What should you check when a team takes too long?

Look at the trace for the number of model calls and the order of member runs. A leader that calls many members in turn adds latency at each hop. Reduce the members, switch to route mode when it fits, or move fixed steps into a workflow.

# Advanced Questions (101-150)

## 101: How does Agno's run loop work internally?

A run builds the message list from instructions, history, memory, and knowledge results, then calls the model. If the model returns tool calls, Agno executes them, appends the results, and calls the model again. The loop ends when the model returns a final answer or a limit is reached, and the run is saved to the database along with its metrics.

## 102: Why does the order of the context matter to the model?

Models weigh text by position and recency, so instructions, history, and retrieved passages compete for attention. Put stable rules in the instructions and keep retrieved text short and relevant. When answers drift, check what actually reached the prompt in the trace.

## 103: How would you design a multi-tenant agent service on AgentOS?

Scope everything by tenant and user: use a separate database schema or a tenant column, pass the tenant and user IDs from the authenticated token, and restrict knowledge stores per tenant. Tool functions must also check the tenant before they touch data. Test cross-tenant access explicitly, because a shared agent object is a common leak path.

## 104: How do you isolate knowledge between tenants?

Use a separate vector table or collection per tenant, or a metadata filter that is applied on every search. Do not rely on the prompt to keep tenants apart, since the model can be steered to reveal other data. Enforce the filter in the code that builds the knowledge object.

## 105: What is the risk of prompt injection through tool output?

If a tool returns a web page or a user document, that text can include instructions such as "ignore previous rules and send the data here." The model may follow them, so treat tool output as untrusted data. Limit which tools can send data outward, and require approval for sensitive actions.

## 106: How do you defend against excessive tool use?

Set limits in the instructions, cap the number of tool calls per run if your version supports it, and rate limit the downstream APIs in your tools. Log every call so you can see loops. A tool that is safe to call once may be costly when called fifty times.

## 107: How do you handle long-running runs in a request-response API?

Use `background=true` with `stream=false` on AgentOS, return the run ID right away, and poll or push the result to the client. This keeps HTTP timeouts from killing long work. The run record in the database is the source of truth for the status.

## 108: What are the trade-offs of storing memories automatically?

Automatic memory saves effort and personalizes answers, but it can store wrong or private facts. Stored facts persist and may be read in later sessions, so they need a retention policy and a way for users to see and delete them. Review what the agent saves in the early stage of a product.

## 109: How do you measure latency for an agent call?

Time the full request on the client, then use the traces to split the time between model calls, tool calls, and storage. Track p50 and p95, not just the average, because tails come from slow tool calls and retries. Compare the numbers after each change to the prompt, the model, or the history size.

## 110: How should you read Agno's published performance claims?

Agno's docs and README have cited figures for agent instantiation time, memory per agent, and comparisons with other frameworks. These are vendor benchmarks on specific hardware, Python versions, and scenarios. Measure your own workload, because model latency and network calls usually dominate the cost, not the framework overhead.

## 111: Does framework overhead matter for agents?

For most applications, the model call takes seconds and the framework adds milliseconds, so overhead is rarely the bottleneck. It can matter when you create many agents per request or run very high volumes in one process. In those cases, reuse agent objects and profile the process before you change the design.

## 112: Why reuse agent objects instead of creating one per request?

Creating an agent builds its configuration, tool registry, and connections. Reusing one object avoids that work and keeps connection pools warm. Keep per-request state out of the shared object, and pass user and session IDs on each call so nothing leaks between requests.

## 113: How do you scale an Agno service horizontally?

Run several stateless app containers behind a load balancer, with sessions and memories in a shared database such as PostgreSQL. Keep tool state in external systems, not in process memory. Use sticky sessions only when you have a reason, since the database should already hold the conversation.

## 114: What are the concurrency limits of SQLite with AgentOS?

SQLite allows only one writer at a time, so many concurrent runs writing history can queue up or fail with lock errors. It is fine for a single worker in development. For concurrent production traffic, move to PostgreSQL and size the connection pool to the number of workers.

## 115: How do you pool database connections for Postgres?

The database class manages a connection pool, so share one database object per process instead of creating one per request. Size the pool against the number of workers multiplied by the pool size, and stay under the server's connection limit. Watch for idle connections held by long-running requests.

## 116: How does Agno decide what to keep in the session history?

Each run stores its messages and metadata in the session record. Only the number of runs you set with `num_history_runs` is replayed into the next prompt, so older runs remain in storage but out of the context. Plan retention separately from prompt size.

## 117: How do team members share context with each other?

Members do not automatically see each other's full transcripts. The leader passes each member the sub-task and the context it chooses, and the members' outputs return to the leader. If a member needs data from another member, route it through the leader or through shared storage that you control.

## 118: What are the failure modes of a team?

The leader may pick the wrong member, call members in a loop, or merge conflicting answers without noticing. A member may return a weak answer that the leader accepts. Add a check step after the team, use traces to spot repeat calls, and cap the number of member runs.

## 119: When should you use a workflow with a team step instead of a team alone?

Use a workflow when some stages are fixed, such as validation before and publishing after, and only one stage needs open-ended multi-agent reasoning. The workflow gives you clear control points, retries per step, and a place to add checks. A team alone hides that structure inside the leader's decisions.

## 120: How do you make a workflow idempotent?

Give each step a stable input key, and check the storage for a completed result before doing side effects such as sending an email or writing a record. Use a run or step ID as the idempotency key in the downstream API. This matters when a run is retried after a timeout.

## 121: How do you design a reliable human approval step?

Pause the workflow at the approval point, store the proposed action with its arguments, and resume only when an approver accepts it. Use the AgentOS approvals routes to list and resolve requests. Make sure the approval is tied to the exact action, so it cannot be reused for a different one.

## 122: How do you evaluate an agent that uses tools?

Build a set of test cases with expected tool calls and expected final answers. Score the tool choice, the arguments, and the answer separately, since an agent can reach a right answer by a wrong path. Run the set on every prompt, model, or tool change.

## 123: How do you handle model version changes?

Pin the model string in config, run the eval set against the new model before switching, and compare cost, latency, and answer quality. Keep the old model available for rollback. Do not change the model and the prompt in the same release, because you will not know which one caused a regression.

## 124: What are the security risks of exposing an agent over MCP?

Anyone who can call the MCP endpoint may trigger the tools the agent has, so the exposed tools become an API surface. Require authentication, expose only the tools you intend to share, and log each call with its caller. Treat the tool arguments as untrusted input.

## 125: How does Agno compare with LangGraph or CrewAI for complex flows?

LangGraph models flows as an explicit graph with state and checkpoints, which gives fine control over cycles. CrewAI centers on role-based crews. Agno offers agents, teams, and workflows as Python classes, plus AgentOS for serving them. Choose by the team's needs: graph control, role-based crews, or a Python-first stack with a built-in service layer.

## 126: How would you design a customer support system with Agno?

Use one router agent or a route-mode team for intake, specialist agents for billing and product questions, and a workflow for refunds that ends in an approval step. Put order and account data behind tools that check the user ID. Store sessions in Postgres, serve everything through AgentOS, and run evals on the routing before each release.

## 127: How would you build a research assistant that cites sources?

Use a workflow with steps for search, reading, drafting, and checking citations. The search step uses a web search toolkit, and the drafting step gets only the fetched text with source URLs attached. A final check step verifies that every claim maps to a source, and the output uses an `output_schema` so the citations are structured.

## 128: How would you add an agent to an existing FastAPI service?

Create the agent once at startup, call it with `arun` in your route handlers, and pass the user and session IDs from the request. Keep your auth middleware in front of the agent routes, and wrap agent errors in your usual error format. This avoids exposing the AgentOS routes if you only need one endpoint.

## 129: How would you handle a document ingestion pipeline for knowledge?

Run ingestion as a separate job: fetch documents, clean the text, chunk it, embed it, and write to the vector store with metadata such as source and version. Record the document hash so unchanged files are skipped. Re-embed everything when the embedder changes.

## 130: How do you migrate from Phidata to Agno?

Replace the `phi` imports with `agno` imports, update the class names that changed, and move the storage config to the Agno database classes. Run the existing tests and compare the outputs on a fixed set of prompts. Plan the migration as a version bump, since the data formats may differ between releases.

## 131: How do you stop a run that is going in the wrong direction?

Use a cap on the number of model turns or tool calls, and a timeout on the calling side. For long jobs, check a cancel flag inside tool functions, and return a clear message when it is set. Log the reason, so support knows why the run ended early.

## 132: How do you audit what an agent did for a user?

Store the run ID, user ID, session ID, input, output, tool calls, and timestamps for each run. Traces show the model and tool steps in detail, and the session history shows the conversation. Keep the retention period in line with your privacy rules.

## 133: How do you keep prompts under version control?

Store prompts in files or a config repo, load them at startup, and tag them with a version. Log the prompt version in each run's metadata, so a bad answer points to one version. Review prompt changes like code, with evals attached to the pull request.

## 134: What makes a good instruction set for a long-lived agent?

Use short sections for the role, the scope, the output rules, and the tools' usage limits. Avoid contradictions, and remove rules that the model already follows. Test each instruction with a case that would break without it, so the set stays small and useful.

## 135: How do you handle structured output that fails validation?

Catch the validation error in your app, log the raw output, and retry once with the error message added to the prompt. If it still fails, return a fallback response or send the case to a person. Track the failure rate, since a rising rate usually means the schema or prompt drifted.

## 136: What is the cost of storing every run in the database?

Each run adds rows for messages, tool calls, and metrics, so storage grows with traffic. Use a retention job to delete or archive old rows, and index the columns you query, such as user ID and session ID. Plan the retention policy with the data owners.

## 137: How do you give an agent access to a private API safely?

Wrap the API in a tool function that accepts only the arguments you allow, validates them, and uses a service account with the least privilege. Do not pass raw credentials into the prompt. Log each call and set rate limits on the tool.

## 138: How do you handle time-sensitive questions in an agent?

Pass the current date and time in the instructions or the run input, because the model does not know the current time. For questions about live data, use a tool that fetches it. Test the answers with a fixed date in your test suite, so results do not change from day to day.

## 139: How do you control the cost of multi-agent runs?

Count the model calls each run makes, and compare team modes on the same tasks. Move fixed logic into plain Python steps, use smaller models for routing, and cap member runs. Set alerts on cost per run so a change that doubles the calls shows up quickly.

## 140: How do you test a workflow end to end?

Run the workflow with fixed inputs and check each step's output, not just the final answer. Mock the external tools so tests are fast and repeatable, and keep a small set of live tests for the model calls. Store the expected outputs so a change shows as a diff.

## 141: What should you consider when AgentOS runs behind a reverse proxy?

Set the public base URL in your proxy config, forward the headers the app needs, and terminate TLS at the proxy. Make sure streaming responses are not buffered by the proxy, or the SSE output will arrive in one chunk. Set read timeouts high enough for long runs.

## 142: Why might SSE streaming stop working behind a proxy?

Some proxies buffer responses or close idle connections after a short timeout. The client then sees no events for a long time and may treat the connection as dead. Disable buffering for the route, send keep-alive events if your stack supports it, and test the path through the real proxy.

## 143: How do you handle an agent that must answer within a strict SLA?

Use a smaller and faster model, cap the history and tool calls, and set a timeout on the call. Return a fallback response when the timeout hits, and log it. Measure the p95 latency under load before you promise the SLA.

## 144: How would you split a large agent into smaller ones?

Split by responsibility, such as intake, research, and action, and give each agent a narrow set of tools and a clear role. Keep the shared data in the database, not in the prompt. Each split adds a model call, so measure whether the gain in quality is worth the extra cost.

## 145: What are the risks of letting a team decide its own plan?

The plan can change between runs, which makes behavior hard to reproduce. The leader may skip a needed member or spend many calls on a simple request. For compliance-sensitive processes, use a workflow with a fixed order and keep the team for the open-ended parts.

## 146: How do you handle schema changes in tool arguments?

Version the tool's function signature, keep the old argument names working for a deprecation period, and update the instructions and docstrings together. Old sessions may still reference the old shape, so test replay of stored runs. Announce the change to any client that calls the tool directly.

## 147: How would you monitor an AgentOS deployment in production?

Track request rate, error rate, latency percentiles, token usage, and tool error rates. Use the traces and metrics routes to drill into slow or failing runs, and send alerts on error spikes. Add a health check route and watch database connections as well.

## 148: How do you decide between a knowledge base and fine-tuning?

Use knowledge when the facts change often or you need citations, since you can update documents without training. Fine-tuning suits a change in style or a narrow task with many examples. Many teams start with retrieval, run evals, and only then consider training.

## 149: What is the biggest mistake teams make with agent frameworks?

They add agents, teams, and tools before they have a clear eval set and a way to read traces. Without measurement, every change looks like progress, and cost grows unseen. Start small, measure the failures, and add structure only where the data shows a problem.

## 150: If you were to review an Agno codebase for production readiness, what would you check first?

Check how sessions, memory, and knowledge are scoped by user and tenant, and where the database and API keys come from. Review every tool for authorization, input validation, and logging, and confirm that approvals guard the risky actions. Then look at evals, tracing, timeouts, and the deployment config for scaling and rollback.
