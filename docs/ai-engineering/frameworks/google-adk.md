# Google Agent Development Kit (ADK) Interview Questions and Answers

_Last updated: December 9, 2026_

Google Agent Development Kit (ADK) is an open-source framework for building AI agents. This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target the Python SDK (`google-adk`, the 2.x line that became generally available in May 2026), and they mention the TypeScript, Go and Java SDKs where they matter. Code examples are in Python.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Google Agent Development Kit (ADK)?](#1-what-is-google-agent-development-kit-adk)
- [2: Which languages and packages does ADK support?](#2-which-languages-and-packages-does-adk-support)
- [3: How do you install ADK for Python?](#3-how-do-you-install-adk-for-python)
- [4: What is the difference between a BaseAgent and an LlmAgent?](#4-what-is-the-difference-between-a-baseagent-and-an-llmagent)
- [5: What does LlmAgent need to be created?](#5-what-does-llmagent-need-to-be-created)
- [6: What does the instruction parameter do?](#6-what-does-the-instruction-parameter-do)
- [7: What is the difference between name and description on an agent?](#7-what-is-the-difference-between-name-and-description-on-an-agent)
- [8: What is a tool in ADK?](#8-what-is-a-tool-in-adk)
- [9: How do you turn a Python function into a tool?](#9-how-do-you-turn-a-python-function-into-a-tool)
- [10: What is a Runner?](#10-what-is-a-runner)
- [11: What is a session?](#11-what-is-a-session)
- [12: What is an event?](#12-what-is-an-event)
- [13: What does InMemoryRunner do?](#13-what-does-inmemoryrunner-do)
- [14: How do you read and write session state from a tool?](#14-how-do-you-read-and-write-session-state-from-a-tool)
- [15: What are the state prefixes app:, user: and temp:?](#15-what-are-the-state-prefixes-app-user-and-temp)
- [16: What is an invocation?](#16-what-is-an-invocation)
- [17: What does the user_id and session_id pass to run_async do?](#17-what-does-the-user_id-and-session_id-pass-to-run_async-do)
- [18: What is a SequentialAgent?](#18-what-is-a-sequentialagent)
- [19: What is a ParallelAgent?](#19-what-is-a-parallelagent)
- [20: What is a LoopAgent and how does it stop?](#20-what-is-a-loopagent-and-how-does-it-stop)
- [21: What are sub_agents and how does transfer work?](#21-what-are-sub_agents-and-how-does-transfer-work)
- [22: What does the model parameter accept?](#22-what-does-the-model-parameter-accept)
- [23: What is output_key?](#23-what-is-output_key)
- [24: What is the google_search tool?](#24-what-is-the-google_search-tool)
- [25: What is AgentTool?](#25-what-is-agenttool)
- [26: What does adk web do?](#26-what-does-adk-web-do)
- [27: What does adk run do?](#27-what-does-adk-run-do)
- [28: How should an ADK agent project be laid out?](#28-how-should-an-adk-agent-project-be-laid-out)
- [29: What is root_agent?](#29-what-is-root_agent)
- [30: What is a callback in ADK?](#30-what-is-a-callback-in-adk)
- [31: What does before_model_callback do?](#31-what-does-before_model_callback-do)
- [32: What is an artifact?](#32-what-is-an-artifact)
- [33: What is memory in ADK?](#33-what-is-memory-in-adk)
- [34: What is an eval set?](#34-what-is-an-eval-set)
- [35: What does adk eval do?](#35-what-does-adk-eval-do)
- [36: What is Vertex AI Agent Engine?](#36-what-is-vertex-ai-agent-engine)
- [37: What is MCP and how does ADK use it?](#37-what-is-mcp-and-how-does-adk-use-it)
- [38: What is A2A and how does ADK use it?](#38-what-is-a2a-and-how-does-adk-use-it)
- [39: How do sessions differ from memory?](#39-how-do-sessions-differ-from-memory)
- [40: What does InMemorySessionService lose on restart?](#40-what-does-inmemorysessionservice-lose-on-restart)
- [41: When should you use a tool and when a sub-agent?](#41-when-should-you-use-a-tool-and-when-a-sub-agent)
- [42: What is generate_content_config?](#42-what-is-generate_content_config)
- [43: What are the Content and Part types?](#43-what-are-the-content-and-part-types)
- [44: How do you send a message to the runner in Python?](#44-how-do-you-send-a-message-to-the-runner-in-python)
- [45: How do you stream events as they arrive?](#45-how-do-you-stream-events-as-they-arrive)
- [46: What does event.is_final_response() tell you?](#46-what-does-eventis_final_response-tell-you)
- [47: How do you get the final text answer from the events?](#47-how-do-you-get-the-final-text-answer-from-the-events)
- [48: What is temperature used for?](#48-what-is-temperature-used-for)
- [49: What is output_schema?](#49-what-is-output_schema)
- [50: Which settings does ADK need to call Gemini?](#50-which-settings-does-adk-need-to-call-gemini)

### Moderate Questions (51-100)

- [51: How does a tool read and write state when it needs the user or session?](#51-how-does-a-tool-read-and-write-state-when-it-needs-the-user-or-session)
- [52: How should a tool report an error?](#52-how-should-a-tool-report-an-error)
- [53: How does a tool save a file as an artifact?](#53-how-does-a-tool-save-a-file-as-an-artifact)
- [54: How do you connect an MCP server with MCPToolset?](#54-how-do-you-connect-an-mcp-server-with-mcptoolset)
- [55: How do you connect to a remote MCP server over HTTP?](#55-how-do-you-connect-to-a-remote-mcp-server-over-http)
- [56: How do you limit which MCP tools an agent sees?](#56-how-do-you-limit-which-mcp-tools-an-agent-sees)
- [57: What is OpenAPIToolset used for?](#57-what-is-openapitoolset-used-for)
- [58: What problems can ParallelAgent cause with state?](#58-what-problems-can-parallelagent-cause-with-state)
- [59: How do you stop a LoopAgent early?](#59-how-do-you-stop-a-loopagent-early)
- [60: How do sequential agents pass data to later steps?](#60-how-do-sequential-agents-pass-data-to-later-steps)
- [61: What happens when an instruction placeholder names a missing key?](#61-what-happens-when-an-instruction-placeholder-names-a-missing-key)
- [62: How can a before_agent_callback skip an agent?](#62-how-can-a-before_agent_callback-skip-an-agent)
- [63: How do you validate tool arguments before a tool runs?](#63-how-do-you-validate-tool-arguments-before-a-tool-runs)
- [64: How do you redact sensitive text from model replies?](#64-how-do-you-redact-sensitive-text-from-model-replies)
- [65: How do you build a simple guardrail in ADK?](#65-how-do-you-build-a-simple-guardrail-in-adk)
- [66: How do you use a database for sessions?](#66-how-do-you-use-a-database-for-sessions)
- [67: What is VertexAiSessionService?](#67-what-is-vertexaisessionservice)
- [68: Does session state survive across runs?](#68-does-session-state-survive-across-runs)
- [69: What does the user: prefix give you in practice?](#69-what-does-the-user-prefix-give-you-in-practice)
- [70: How long does a temp: key last?](#70-how-long-does-a-temp-key-last)
- [71: How does an agent use memory with InMemoryMemoryService?](#71-how-does-an-agent-use-memory-with-inmemorymemoryservice)
- [72: What is VertexAiMemoryBankService?](#72-what-is-vertexaimemorybankservice)
- [73: How do InMemoryArtifactService and GcsArtifactService differ?](#73-how-do-inmemoryartifactservice-and-gcsartifactservice-differ)
- [74: How do you stream partial text to a UI?](#74-how-do-you-stream-partial-text-to-a-ui)
- [75: What is RunConfig for?](#75-what-is-runconfig-for)
- [76: What is the difference between a transfer and an AgentTool call?](#76-what-is-the-difference-between-a-transfer-and-an-agenttool-call)
- [77: What does disallow_transfer_to_parent do?](#77-what-does-disallow_transfer_to_parent-do)
- [78: How do you build a coordinator with specialist agents?](#78-how-do-you-build-a-coordinator-with-specialist-agents)
- [79: How do you run branches in parallel and then merge the results?](#79-how-do-you-run-branches-in-parallel-and-then-merge-the-results)
- [80: How do you use a different model provider with ADK?](#80-how-do-you-use-a-different-model-provider-with-adk)
- [81: What is BuiltInPlanner used for?](#81-what-is-builtinplanner-used-for)
- [82: What is BuiltInCodeExecutor?](#82-what-is-builtincodeexecutor)
- [83: How do you write an eval set file for adk eval?](#83-how-do-you-write-an-eval-set-file-for-adk-eval)
- [84: What are tool trajectory and response match scores?](#84-what-are-tool-trajectory-and-response-match-scores)
- [85: How do you run evaluations in pytest?](#85-how-do-you-run-evaluations-in-pytest)
- [86: How do you debug an agent with adk web?](#86-how-do-you-debug-an-agent-with-adk-web)
- [87: How does ADK emit traces and metrics?](#87-how-does-adk-emit-traces-and-metrics)
- [88: How do you deploy an agent to Cloud Run?](#88-how-do-you-deploy-an-agent-to-cloud-run)
- [89: How do you deploy an agent to Vertex AI Agent Engine?](#89-how-do-you-deploy-an-agent-to-vertex-ai-agent-engine)
- [90: How does a client call an agent deployed on Agent Engine?](#90-how-does-a-client-call-an-agent-deployed-on-agent-engine)
- [91: Where does ADK read secrets and environment settings during local runs?](#91-where-does-adk-read-secrets-and-environment-settings-during-local-runs)
- [92: How do you test an agent without calling the real model?](#92-how-do-you-test-an-agent-without-calling-the-real-model)
- [93: How do you set retries for model calls?](#93-how-do-you-set-retries-for-model-calls)
- [94: How do you expose an ADK agent as an A2A server?](#94-how-do-you-expose-an-adk-agent-as-an-a2a-server)
- [95: How do you call a remote A2A agent from an ADK agent?](#95-how-do-you-call-a-remote-a2a-agent-from-an-adk-agent)
- [96: How do you handle several users on one server?](#96-how-do-you-handle-several-users-on-one-server)
- [97: How do you limit cost in a multi-step agent?](#97-how-do-you-limit-cost-in-a-multi-step-agent)
- [98: When should you use a workflow agent instead of an LLM-driven agent?](#98-when-should-you-use-a-workflow-agent-instead-of-an-llm-driven-agent)
- [99: How do you reset a conversation?](#99-how-do-you-reset-a-conversation)
- [100: What should you check before moving an ADK agent to production?](#100-what-should-you-check-before-moving-an-adk-agent-to-production)

### Advanced Questions (101-150)

- [101: What fields does an ADK Event carry?](#101-what-fields-does-an-adk-event-carry)
- [102: How does a state change from a tool reach the session?](#102-how-does-a-state-change-from-a-tool-reach-the-session)
- [103: What happens inside the runner loop for one user message?](#103-what-happens-inside-the-runner-loop-for-one-user-message)
- [104: What does include_contents control?](#104-what-does-include_contents-control)
- [105: What is the difference between instruction and static_instruction?](#105-what-is-the-difference-between-instruction-and-static_instruction)
- [106: What does a custom session service need to implement?](#106-what-does-a-custom-session-service-need-to-implement)
- [107: How do you scale session storage across many servers?](#107-how-do-you-scale-session-storage-across-many-servers)
- [108: What is the cost of memory retrieval?](#108-what-is-the-cost-of-memory-retrieval)
- [109: How does ADK handle credentials for tools?](#109-how-does-adk-handle-credentials-for-tools)
- [110: Why is prompt injection a risk for agents with tools?](#110-why-is-prompt-injection-a-risk-for-agents-with-tools)
- [111: How do you apply least privilege to MCP tools?](#111-how-do-you-apply-least-privilege-to-mcp-tools)
- [112: How does ADK 2.0 change the workflow model?](#112-how-does-adk-20-change-the-workflow-model)
- [113: What does it mean that BaseAgent now subclasses BaseNode in 2.0?](#113-what-does-it-mean-that-baseagent-now-subclasses-basenode-in-20)
- [114: What should you check when moving session data from 1.x to 2.0?](#114-what-should-you-check-when-moving-session-data-from-1x-to-20)
- [115: How do you handle partial events in a web UI?](#115-how-do-you-handle-partial-events-in-a-web-ui)
- [116: How do you cancel a run that is taking too long?](#116-how-do-you-cancel-a-run-that-is-taking-too-long)
- [117: Why does tool idempotency matter in agents?](#117-why-does-tool-idempotency-matter-in-agents)
- [118: Should you evaluate the final answer or the tool trajectory?](#118-should-you-evaluate-the-final-answer-or-the-tool-trajectory)
- [119: How do you run evals in continuous integration?](#119-how-do-you-run-evals-in-continuous-integration)
- [120: How do you measure cost and latency for an agent?](#120-how-do-you-measure-cost-and-latency-for-an-agent)
- [121: How does Agent Engine handle sessions and memory?](#121-how-does-agent-engine-handle-sessions-and-memory)
- [122: What is an agent card in A2A?](#122-what-is-an-agent-card-in-a2a)
- [123: How do you version an agent that other teams call through A2A?](#123-how-do-you-version-an-agent-that-other-teams-call-through-a2a)
- [124: How do you prevent infinite loops between agents?](#124-how-do-you-prevent-infinite-loops-between-agents)
- [125: What is lost when an agent transfers to a sub-agent?](#125-what-is-lost-when-an-agent-transfers-to-a-sub-agent)
- [126: How do you avoid state key collisions in a ParallelAgent?](#126-how-do-you-avoid-state-key-collisions-in-a-parallelagent)
- [127: How do you test memory-based behavior?](#127-how-do-you-test-memory-based-behavior)
- [128: How do you roll out a new agent version without breaking users?](#128-how-do-you-roll-out-a-new-agent-version-without-breaking-users)
- [129: How do you handle rate limits from the model API?](#129-how-do-you-handle-rate-limits-from-the-model-api)
- [130: How do you add a fallback model?](#130-how-do-you-add-a-fallback-model)
- [131: How does structured output compare with tool calling?](#131-how-does-structured-output-compare-with-tool-calling)
- [132: How do you add human approval before a sensitive action?](#132-how-do-you-add-human-approval-before-a-sensitive-action)
- [133: How do you pass user credentials to an MCP server?](#133-how-do-you-pass-user-credentials-to-an-mcp-server)
- [134: How do you keep tenants isolated in one ADK deployment?](#134-how-do-you-keep-tenants-isolated-in-one-adk-deployment)
- [135: How do you keep long sessions within the context window?](#135-how-do-you-keep-long-sessions-within-the-context-window)
- [136: How do you make agent tests repeatable?](#136-how-do-you-make-agent-tests-repeatable)
- [137: How do you mock a model response with a callback?](#137-how-do-you-mock-a-model-response-with-a-callback)
- [138: How do you reduce latency in a multi-agent flow?](#138-how-do-you-reduce-latency-in-a-multi-agent-flow)
- [139: How would you design a customer support agent in ADK?](#139-how-would-you-design-a-customer-support-agent-in-adk)
- [140: How would you build a research pipeline with workflow agents?](#140-how-would-you-build-a-research-pipeline-with-workflow-agents)
- [141: How do you keep personal data out of logs and traces?](#141-how-do-you-keep-personal-data-out-of-logs-and-traces)
- [142: How do you choose between ADK and other agent frameworks?](#142-how-do-you-choose-between-adk-and-other-agent-frameworks)
- [143: How do you handle a server with hundreds of MCP tools?](#143-how-do-you-handle-a-server-with-hundreds-of-mcp-tools)
- [144: How do you run a long job that outlasts one request?](#144-how-do-you-run-a-long-job-that-outlasts-one-request)
- [145: How do you debug a LoopAgent that never exits?](#145-how-do-you-debug-a-loopagent-that-never-exits)
- [146: What goes wrong with InMemorySessionService behind a load balancer?](#146-what-goes-wrong-with-inmemorysessionservice-behind-a-load-balancer)
- [147: Why would the wrong sub-agent receive a request?](#147-why-would-the-wrong-sub-agent-receive-a-request)
- [148: How do transfers compare with AgentTool calls for cost?](#148-how-do-transfers-compare-with-agenttool-calls-for-cost)
- [149: How do you pin ADK versions safely?](#149-how-do-you-pin-adk-versions-safely)
- [150: How do you authenticate an ADK agent to Gemini in production?](#150-how-do-you-authenticate-an-adk-agent-to-gemini-in-production)

---

# Easy Questions (1-50)

## 1: What is Google Agent Development Kit (ADK)?

ADK is an open-source framework from Google for building AI agents. An agent is a program where a language model decides what to do next, calls tools, and reads the results until the task is done. ADK gives you the agent classes, tool calling, session and state handling, a runner that drives the loop, a local dev UI, evaluation tools, and deployment paths to Google Cloud.

## 2: Which languages and packages does ADK support?

ADK has four SDKs that share the same ideas:

- Python: `pip install google-adk`
- TypeScript: `npm install @google/adk` (Node.js 20.19 or newer)
- Go: `go get google.golang.org/adk`
- Java: Maven artifact `com.google.adk:google-adk`

Python is the most complete SDK, and most examples in documentation use it. Package names and APIs can differ slightly between the SDKs, so check the docs for the language you use.

## 3: How do you install ADK for Python?

Create a virtual environment and install the package from PyPI. ADK for Python needs Python 3.11 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install google-adk
```

## 4: What is the difference between a BaseAgent and an LlmAgent?

`BaseAgent` is the base class for all agents. It defines how an agent runs and what it yields. `LlmAgent` is the agent that uses a language model. It builds a prompt from its instruction, sends it to the model, and runs any tool calls the model asks for. Workflow agents such as `SequentialAgent` also extend the base class, but they do not call a model themselves.

## 5: What does LlmAgent need to be created?

At minimum you pass a `name` and a `model`. Most agents also get an `instruction`, a `description`, and a list of `tools`.

```python
from google.adk.agents import LlmAgent

root_agent = LlmAgent(
    name="weather_helper",
    model="gemini-2.5-flash",
    description="Answers questions about the weather.",
    instruction="Use the tools to answer weather questions. Be short.",
    tools=[],
)
```

## 6: What does the instruction parameter do?

`instruction` is the system-level text that the model sees on each turn. Use it for the role, the rules, and how to use the tools. It can include placeholders that read from session state, such as `{user_city}`, which ADK fills in before each model call.

## 7: What is the difference between name and description on an agent?

`name` is an identifier. It must be a valid Python identifier and unique inside an agent tree. `description` is a short summary that other agents read when they decide which sub-agent to hand a task to. A vague description leads to wrong transfers, so write it as a clear statement of what the agent does.

## 8: What is a tool in ADK?

A tool is a capability the model can call during a run, such as looking up a database row or calling an API. The model sees the tool's name, description, and parameters. When it wants the tool, it returns a function call. ADK runs the function, sends the result back to the model, and the model continues.

## 9: How do you turn a Python function into a tool?

Pass a plain Python function in the `tools` list. ADK reads the function name, its type hints and its docstring to build the tool schema, so the docstring is what the model reads.

```python
def get_weather(city: str) -> dict:
    """Return the current weather for a city.

    Args:
        city: The city name, for example "Berlin".
    """
    return {"city": city, "temp_c": 18, "sky": "cloudy"}


weather_agent = LlmAgent(
    name="weather_agent",
    model="gemini-2.5-flash",
    instruction="Answer weather questions with the get_weather tool.",
    tools=[get_weather],
)
```

## 10: What is a Runner?

The `Runner` is the object that drives an agent. You give it an agent, an app name, and services for sessions, artifacts and memory. When you send it a new user message, it loads the session, calls the agent, handles tool calls and events, saves the events, and yields them to your code.

## 11: What is a session?

A session is one conversation between a user and an app. It holds the event history and a `state` dictionary. Each session belongs to an `app_name`, a `user_id` and a `session_id`. The session service is responsible for creating, loading and saving sessions.

## 12: What is an event?

An event is one item in the history of a run. Model replies, tool calls, tool results, state changes and transfers between agents are all events. Each event has an `author` (the agent or `user` that produced it), an `invocation_id`, and optional `actions` such as state changes.

## 13: What does InMemoryRunner do?

`InMemoryRunner` is a convenience runner that uses in-memory services for sessions, artifacts and memory. It is useful for tests and quick scripts. Data is lost when the process stops, so use a database-backed session service for real deployments.

## 14: How do you read and write session state from a tool?

Tools receive a `ToolContext` argument when the function declares it. The context has a `state` object that you read and write like a dictionary.

```python
from google.adk.tools import ToolContext


def remember_city(city: str, tool_context: ToolContext) -> str:
    """Store the city the user asked about."""
    tool_context.state["last_city"] = city
    return f"Saved {city}."
```

## 15: What are the state prefixes app:, user: and temp:?

The prefix decides how long a state key lives.

- No prefix: the key belongs to the current session.
- `user:` keys are shared by all sessions of the same user.
- `app:` keys are shared by all users and sessions of the app.
- `temp:` keys are kept only for the current invocation and are not saved.

## 16: What is an invocation?

An invocation is one run of the runner for one new user message. It starts when you call the runner with a new message and ends when the agent produces a final answer or stops. Several model calls and tool calls can happen inside one invocation. Events from the same invocation share an `invocation_id`.

## 17: What does the user_id and session_id pass to run_async do?

They tell the runner which session to load and which user it belongs to. The runner loads the session's history and state, adds the new message, runs the agent, and saves the new events back to that session. Using the same ids continues the same conversation.

## 18: What is a SequentialAgent?

`SequentialAgent` runs its `sub_agents` one after another in the order given. Each sub-agent sees the state that the previous ones wrote. Use it for fixed pipelines, such as "extract, then summarize, then format".

```python
from google.adk.agents import LlmAgent, SequentialAgent

pipeline = SequentialAgent(
    name="report_pipeline",
    sub_agents=[
        LlmAgent(name="extract", model="gemini-2.5-flash",
                 instruction="Extract the key facts from the text.",
                 output_key="facts"),
        LlmAgent(name="write", model="gemini-2.5-flash",
                 instruction="Write a short report from {facts}."),
    ],
)
```

## 19: What is a ParallelAgent?

`ParallelAgent` runs its `sub_agents` at the same time and waits for all of them to finish. Use it when the sub-tasks do not depend on each other, such as checking three sources at once. Give each branch its own `output_key`, so the branches do not write to the same state key.

## 20: What is a LoopAgent and how does it stop?

`LoopAgent` runs its sub-agents in a repeating cycle. It stops when a sub-agent sets `escalate` in its actions, or when it reaches `max_iterations`. Always set `max_iterations` as a safety limit. A typical use is a draft and review loop.

## 21: What are sub_agents and how does transfer work?

An `LlmAgent` can list other agents in `sub_agents`. The model can then transfer control to one of them. The sub-agent takes over the conversation, and its description helps the model choose the right one. The transfer is recorded as an event, so the history shows which agent answered.

## 22: What does the model parameter accept?

It accepts the model name as a string, such as `"gemini-2.5-flash"`, which ADK sends to Gemini. It can also accept a model object, such as a `LiteLlm` wrapper for other providers. Model names change over time, so check the current list in the Google docs before you pick one.

## 23: What is output_key?

`output_key` tells ADK to save the agent's final text reply into session state under that key. The next agent in a sequence can then read it with a placeholder such as `{facts}` in its instruction. It is the usual way to pass results between agents.

## 24: What is the google_search tool?

`google_search` is a built-in tool from `google.adk.tools` that lets a Gemini model run a Google Search while it answers. It is a model-side tool, so you add it to `tools` like any other tool. Built-in tools like this one have limits on which other tools can be used alongside them, so check the docs when you combine them.

## 25: What is AgentTool?

`AgentTool` wraps an agent so that another agent can call it like a function. The parent agent sends a request, the wrapped agent runs in its own loop, and the final answer comes back as the tool result. Unlike a transfer, control returns to the parent after the call.

## 26: What does adk web do?

`adk web` starts a local development UI in the browser. You pick an agent from a list, chat with it, and inspect each event, tool call and state change in the trace view. It runs against the agent folders in the current directory, so it is the quickest way to test an agent before you write any client code.

## 27: What does adk run do?

`adk run` starts an agent in the terminal and lets you chat with it line by line. It is useful for quick checks and scripting. Use `adk web` when you want a visual trace of the events.

## 28: How should an ADK agent project be laid out?

ADK looks for agent packages in a folder. Each agent folder is a Python package with an `__init__.py` that imports the agent module, and the agent module defines a variable named `root_agent`.

```text
my_agents/
  weather_agent/
    __init__.py   # from . import agent
    agent.py      # defines root_agent = LlmAgent(...)
    .env          # GOOGLE_API_KEY=... (optional)
```

## 29: What is root_agent?

`root_agent` is the variable name that ADK tools look for in an agent module. `adk web`, `adk run` and `adk deploy` all load the agent from this variable. If the name is missing or points to the wrong object, the tools cannot start the agent.

## 30: What is a callback in ADK?

A callback is a function that ADK calls at a fixed point in the run, such as before a model call or after a tool call. Callbacks let you log, change the request, block a call, or change the result, without changing the agent's code. Most agent types accept callbacks as constructor parameters.

## 31: What does before_model_callback do?

ADK calls it with the callback context and the outgoing `LlmRequest` before each model request. If it returns `None`, the request goes on as normal. If it returns an `LlmResponse`, ADK skips the model call and uses that response instead. Use it for guardrails, caching and logging.

## 32: What is an artifact?

An artifact is a named binary or text file that belongs to a session or user, such as a PDF, an image or a CSV. Artifacts are stored by an artifact service and are versioned, so you can keep a history of a file. They are a different thing from session state, which holds small values in a dictionary.

## 33: What is memory in ADK?

Memory is long-term knowledge that lasts across sessions. The memory service stores information from past sessions and can search it later. It is separate from session state, which only covers one conversation or one user's state dictionary. Agents reach memory through tools such as `load_memory`.

## 34: What is an eval set?

An eval set is a file that holds test cases for an agent. Each case has a user message, the expected tool calls or the expected final answer, and sometimes the starting state. ADK runs the agent on each case and scores the result, so you can detect regressions when you change a prompt or a tool.

## 35: What does adk eval do?

`adk eval` runs an agent against an eval set and prints the scores. It checks the criteria you configure, such as tool use and answer match. You use it in CI to catch regressions when prompts, models or tools change.

## 36: What is Vertex AI Agent Engine?

Agent Engine is a managed service on Google Cloud for running agents in production. You deploy an ADK agent to it and it handles hosting, scaling, sessions and memory for you. Agent Engine is part of Vertex AI, and it is the managed alternative to running your own server on Cloud Run.

## 37: What is MCP and how does ADK use it?

MCP (Model Context Protocol) is an open protocol for connecting AI apps to tools and data sources. An MCP server exposes tools, and a client calls them. ADK can use MCP servers as tools through `MCPToolset`, so an agent can call tools from any MCP server without custom wrapper code.

## 38: What is A2A and how does ADK use it?

A2A (Agent2Agent protocol) is an open protocol for agents to talk to other agents over HTTP, even when they are built with different frameworks. Each agent publishes an agent card that describes what it can do. ADK can expose an agent as an A2A server and can call a remote A2A agent as a sub-agent.

## 39: How do sessions differ from memory?

A session is the history of one conversation, plus its state. Memory is knowledge that lasts across many sessions, such as a user's preferences or facts from earlier chats. Sessions are read and written on every turn, while memory is usually searched on demand.

## 40: What does InMemorySessionService lose on restart?

It keeps sessions in the process's RAM. When the process stops or restarts, every session, its events and its state are gone. It works for development and tests. For production, use a database-backed session service, such as `DatabaseSessionService` or `VertexAiSessionService`.

## 41: When should you use a tool and when a sub-agent?

Use a tool for a single, well-defined action with clear inputs and outputs, such as a lookup or an API call. Use a sub-agent when the work needs its own instructions, its own reasoning, or its own tools. A sub-agent can plan several steps, while a tool runs one function.

## 42: What is generate_content_config?

It is an optional setting on an `LlmAgent` that passes model options such as `temperature`, `max_output_tokens`, and `top_p` to the model. The types come from the `google.genai` package. Lower temperature makes the output more predictable, which helps with tool calls and evaluation.

```python
from google.genai import types

agent = LlmAgent(
    name="classifier",
    model="gemini-2.5-flash",
    instruction="Label the ticket as bug, question or request.",
    generate_content_config=types.GenerateContentConfig(temperature=0.1),
)
```

## 43: What are the Content and Part types?

`types.Content` is one message in the conversation. It has a `role` (such as `user` or `model`) and a list of `parts`. A `types.Part` holds one piece of data, such as text, an image, a function call or a function response. You build these objects when you send a message to the runner.

## 44: How do you send a message to the runner in Python?

Build a `types.Content` with the user's text, then call `run_async` with the user id, session id and the message. The runner returns an async iterator of events.

```python
import asyncio
from google.adk.runners import InMemoryRunner
from google.genai import types

runner = InMemoryRunner(agent=root_agent, app_name="weather_app")


async def main():
    session = await runner.session_service.create_session(
        app_name="weather_app", user_id="u1"
    )
    message = types.Content(role="user", parts=[types.Part(text="Weather in Berlin?")])
    async for event in runner.run_async(
        user_id="u1", session_id=session.id, new_message=message
    ):
        if event.is_final_response() and event.content:
            print(event.content.parts[0].text)


asyncio.run(main())
```

## 45: How do you stream events as they arrive?

`run_async` yields events while the run is still going, so you can print each one as it arrives. You can also set a streaming mode through `RunConfig`, which controls whether the model sends partial text chunks. Partial events are marked with `partial`, and you should show them in the UI but save only the final version.

## 46: What does event.is_final_response() tell you?

It returns `True` for the event that ends the agent's turn with a reply for the user. Earlier events can be tool calls, tool results or partial text. Filter on this method when you only want the answer to show.

## 47: How do you get the final text answer from the events?

Loop over the events, keep the one where `is_final_response()` is true, and read the text from `event.content.parts`. Check that `event.content` is not `None` first, because some events carry only actions or tool data.

## 48: What is temperature used for?

Temperature controls how random the model's choices are. Lower values make the output more consistent, which is better for tool calling, classification and tests. Higher values give more varied text, which suits brainstorming. Set it through `generate_content_config`.

## 49: What is output_schema?

`output_schema` tells the model to return JSON that matches a Pydantic model. ADK validates the reply against the schema. The model is then constrained to the schema, so you cannot rely on it to use tools in the same agent. Put structured output on a final agent that only formats results.

## 50: Which settings does ADK need to call Gemini?

For the Gemini API through Google AI Studio, set `GOOGLE_API_KEY`. To use Vertex AI instead, set `GOOGLE_GENAI_USE_VERTEXAI=TRUE`, plus `GOOGLE_CLOUD_PROJECT` and `GOOGLE_CLOUD_LOCATION`, and sign in with Google Cloud credentials. The `adk web` and `adk run` commands read these values from a `.env` file in the agent folder.

# Moderate Questions (51-100)

## 51: How does a tool read and write state when it needs the user or session?

Declare a `tool_context: ToolContext` parameter. ADK passes the context in automatically, and the model never sees that parameter. The context exposes `state`, `user_id` and `session_id`, and it also has methods for artifacts.

```python
from google.adk.tools import ToolContext


def add_to_cart(item: str, tool_context: ToolContext) -> dict:
    """Add an item to the user's cart."""
    cart = tool_context.state.get("cart", [])
    cart.append(item)
    tool_context.state["cart"] = cart
    return {"cart": cart}
```

## 52: How should a tool report an error?

Return a dict that describes the problem, such as `{"status": "error", "message": "City not found"}`. The model reads the result and can retry or explain the problem to the user. Raising an exception also works, but a structured error gives the model more to work with, and it keeps the run going.

## 53: How does a tool save a file as an artifact?

Use `tool_context.save_artifact`. It takes a file name and a `types.Part`, and it returns the version number. Other tools or later turns can read the file back with `tool_context.load_artifact`. The artifact service in the runner decides where the bytes go.

```python
from google.genai import types


async def save_report(text: str, tool_context: ToolContext) -> str:
    """Save the report text as an artifact."""
    part = types.Part(text=text)
    version = await tool_context.save_artifact("report.txt", part)
    return f"Saved report.txt (version {version})."
```

## 54: How do you connect an MCP server with MCPToolset?

Create an `MCPToolset` with connection parameters and pass it in the `tools` list. For a local server that talks over stdin and stdout, use `StdioConnectionParams` with the command to start it.

```python
from mcp import StdioServerParameters
from google.adk.tools.mcp_tool import MCPToolset, StdioConnectionParams

files_tools = MCPToolset(
    connection_params=StdioConnectionParams(
        server_params=StdioServerParameters(
            command="npx",
            args=["-y", "@modelcontextprotocol/server-filesystem", "/tmp/demo"],
        ),
    ),
)
```

## 55: How do you connect to a remote MCP server over HTTP?

Use the streamable HTTP connection parameters, which hold the server URL and any headers. This is the usual choice for hosted MCP servers. Keep secrets out of the code and read them from environment variables when you build the headers.

## 56: How do you limit which MCP tools an agent sees?

Use the tool filter option of `MCPToolset` to list the tool names you allow. A server can expose dozens of tools, and every tool description uses up context tokens and gives the model another choice. A short allowlist keeps the model focused and cheaper to run.

## 57: What is OpenAPIToolset used for?

`OpenAPIToolset` builds ADK tools from an OpenAPI specification. Each operation in the spec becomes a callable tool, so you can connect an agent to an existing REST API without writing a wrapper function for each endpoint. Review the generated tool names and descriptions, because the model relies on them.

## 58: What problems can ParallelAgent cause with state?

Branches run at the same time, so two branches that write the same key race each other, and the last write wins. Give every branch its own `output_key`, then read all of them in a later agent. Also avoid relying on the order in which the branches finish.

## 59: How do you stop a LoopAgent early?

A sub-agent (usually a checker) sets `tool_context.actions.escalate = True` in a tool, or the matching event action. The loop sees the escalate signal and stops. Keep `max_iterations` as a second guard so a bad prompt cannot loop forever.

```python
from google.adk.tools import ToolContext


def mark_done(tool_context: ToolContext) -> str:
    """Call this when the draft passes review."""
    tool_context.actions.escalate = True
    return "Review passed."
```

## 60: How do sequential agents pass data to later steps?

Each agent writes its result to a state key through `output_key`. The next agent reads that key with a placeholder in its instruction, such as `{draft}`. Placeholders are filled from state before the model call, so keep the key names stable.

## 61: What happens when an instruction placeholder names a missing key?

ADK raises an error if the key is missing from state, which stops the run. Mark keys that may be missing with a question mark, such as `{nickname?}`, to make the placeholder optional. Use optional placeholders when a key depends on the user's choices.

## 62: How can a before_agent_callback skip an agent?

`before_agent_callback` runs before the agent starts. If it returns a `types.Content`, ADK uses that content as the agent's reply and does not run the agent. Return `None` to let the agent run normally. Use it to answer from a cache or to block a request that breaks a rule.

## 63: How do you validate tool arguments before a tool runs?

Use `before_tool_callback`. ADK calls it with the tool, its arguments and the context. Return a dict to use as the tool result and skip the real call, or return `None` to run the tool. This is a good place to check values, such as a date range or an allowed account id.

## 64: How do you redact sensitive text from model replies?

Use `after_model_callback`. It receives the `LlmResponse` after the model answers, and you can change its text before ADK uses it. Redact card numbers or emails there. Also redact the logs, because the raw reply may still be stored elsewhere.

## 65: How do you build a simple guardrail in ADK?

Put checks in the callbacks. In `before_model_callback`, reject a request that asks for a banned topic by returning a fixed `LlmResponse`. In `before_tool_callback`, block tool calls that break a policy. Keep the rules in code, because the model can ignore instructions in the prompt.

## 66: How do you use a database for sessions?

Use `DatabaseSessionService` with a SQLAlchemy database URL. It stores the sessions, events and state in tables that ADK creates. This keeps conversations after a restart and lets several server instances share them.

```python
from google.adk.sessions import DatabaseSessionService

session_service = DatabaseSessionService(
    db_url="postgresql+psycopg2://user:pass@localhost/adk"
)
```

## 67: What is VertexAiSessionService?

It is a session service that stores sessions in Vertex AI, which is the storage used by Agent Engine. Use it when the agent runs on Google Cloud and you want the platform to manage session storage. It needs a Google Cloud project and location.

## 68: Does session state survive across runs?

Yes, for the same `app_name`, `user_id` and `session_id`. The runner loads the state at the start of each run, and changes made in earlier runs are still there. State is saved with the events, so a database-backed session service keeps it after a restart.

## 69: What does the user: prefix give you in practice?

Keys with the `user:` prefix are shared across all sessions of the same user. A preferred language saved as `user:language` is available in a new chat the next day. Keys without the prefix are lost when that session is no longer used.

## 70: How long does a temp: key last?

A `temp:` key lives only for the current invocation. It is not saved to the session, so it is gone when the run ends. Use it for scratch values that one tool passes to the next agent in the same turn.

## 71: How does an agent use memory with InMemoryMemoryService?

Give the runner a memory service, then add the `load_memory` tool to the agent. The agent calls the tool to search past sessions when it needs them. `InMemoryMemoryService` keeps the memories in process, so they are lost on restart, which makes it useful for tests only.

## 72: What is VertexAiMemoryBankService?

It is a memory service backed by Vertex AI Memory Bank. It stores facts extracted from sessions and returns the relevant ones when you search. Use it when you want long-term memory managed by Google Cloud instead of your own database.

## 73: How do InMemoryArtifactService and GcsArtifactService differ?

`InMemoryArtifactService` keeps artifacts in process memory, so they vanish on restart. `GcsArtifactService` stores them in a Google Cloud Storage bucket, so they persist and can be shared by several servers. Pick the Cloud Storage service for production when files must survive a restart.

## 74: How do you stream partial text to a UI?

Set the streaming mode in `RunConfig` and read the events in a loop. Send each partial text event to the client, and when `is_final_response()` is true, save the complete answer. Partial events do not carry the full answer, so do not store them as the reply.

## 75: What is RunConfig for?

`RunConfig` holds options for one run, such as the streaming mode and the limit on model calls. You pass it to `run_async` for a single request. Options set in `RunConfig` do not change the agent definition, so the same agent can run with different settings.

## 76: What is the difference between a transfer and an AgentTool call?

A transfer hands the whole conversation to another agent, and the original agent does not get control back on its own. An AgentTool call runs the other agent as a function, sends back one answer, and the parent keeps control. Choose transfer for routing to a specialist, and AgentTool when the parent must use the answer.

## 77: What does disallow_transfer_to_parent do?

It is an option on an `LlmAgent` that stops a sub-agent from handing the conversation back up to its parent. Use it when a specialist should finish its job and then stay in control of its own task. Pair it with `disallow_transfer_to_peers` if the specialist should not move sideways either.

## 78: How do you build a coordinator with specialist agents?

Create the specialists with clear descriptions, then create a coordinator with them in `sub_agents`. The coordinator's instruction says when to hand off to each one. The model picks the specialist from the descriptions, so the descriptions do most of the routing work.

## 79: How do you run branches in parallel and then merge the results?

Put the branches in a `ParallelAgent`, give each an `output_key`, and put that parallel agent inside a `SequentialAgent`. The next agent in the sequence reads each key and merges the text. This pattern is common for fan-out research tasks.

## 80: How do you use a different model provider with ADK?

ADK has a `LiteLlm` wrapper for models that LiteLLM supports, so you can pass that wrapper as the `model` of an `LlmAgent`. Install the extra package it needs and set the provider's API key. Check the current ADK docs for the exact import path, because the wrapper has moved between versions.

## 81: What is BuiltInPlanner used for?

A planner changes how the model reasons before it answers. `BuiltInPlanner` turns on the model's own thinking mode through a `ThinkingConfig`. Use it for harder tasks where the model should reason before it calls tools.

## 82: What is BuiltInCodeExecutor?

It is a code executor that lets a Gemini model run Python code in a sandbox provided by the model platform. The model writes the code, the platform runs it, and the result returns to the model. Use it for calculations or data checks, and remember that the generated code is not reviewed by your app.

## 83: How do you write an eval set file for adk eval?

Each eval set is a JSON file with a list of eval cases. Each case has a conversation with the user message and the expected final response, plus the expected tool calls for the trajectory check. Keep the file in the agent folder, then run `adk eval` with the agent path and the eval set file.

## 84: What are tool trajectory and response match scores?

The tool trajectory score checks whether the agent called the expected tools, in the expected order, with the expected arguments. The response match score checks how similar the final answer is to the expected answer. Use the trajectory score for agent logic and the response score for wording, since the final text can vary between runs.

## 85: How do you run evaluations in pytest?

Call `AgentEvaluator.evaluate` with the agent module path and the eval set file in a test. The test fails when a score is below the threshold. This makes evals part of the normal test run and lets CI block a bad prompt change.

## 86: How do you debug an agent with adk web?

Open the trace view for the run. It lists every event, the model requests, the tool calls and their arguments, the state changes and transfers. Use it to find the step where the agent chose the wrong tool or lost a value, rather than guessing from the final answer.

## 87: How does ADK emit traces and metrics?

ADK emits OpenTelemetry spans for agent runs, model calls and tool calls. You export them to a backend such as Cloud Trace or any OpenTelemetry collector. Spans show latency and token counts per step, which helps when a run is slow or expensive.

## 88: How do you deploy an agent to Cloud Run?

Use `adk deploy cloud_run` with the agent folder and a project and region. The command builds a container and deploys it as a Cloud Run service with the ADK web server. You manage scaling, IAM and secrets like any other Cloud Run service.

## 89: How do you deploy an agent to Vertex AI Agent Engine?

Use `adk deploy agent_engine` with the agent folder, the project and the staging bucket. The command packages the agent and creates an Agent Engine resource. After that you call the agent through the Vertex AI client, and Agent Engine runs the sessions.

## 90: How does a client call an agent deployed on Agent Engine?

The client uses the Vertex AI SDK to find the deployed agent by its resource name. It creates a session, then sends messages and reads the streamed events. The session lives on the Agent Engine side, so the client only keeps the session id.

## 91: Where does ADK read secrets and environment settings during local runs?

`adk web` and `adk run` load the `.env` file in the agent folder. Keep API keys and project ids there, and keep the file out of version control. In production, use the secret manager of the host platform and set the values as environment variables.

## 92: How do you test an agent without calling the real model?

Use a `before_model_callback` that returns a fixed `LlmResponse` in tests. The agent then runs its own logic and the tools, but the model never runs. This makes tests fast, free and repeatable. Keep a separate set of evals that use the real model.

## 93: How do you set retries for model calls?

Pass `HttpOptions` with `HttpRetryOptions` to the `generate_content_config` of the agent. Set the number of attempts and the backoff. This helps with transient errors, such as rate limits or brief outages, without custom retry code.

```python
from google.genai import types

retry_config = types.GenerateContentConfig(
    http_options=types.HttpOptions(
        retry_options=types.HttpRetryOptions(attempts=4)
    )
)
```

## 94: How do you expose an ADK agent as an A2A server?

ADK has a helper that wraps an agent as an A2A server. The helper builds the agent card from the agent's name and description, and it serves the protocol endpoints over HTTP. Run the result with an ASGI server such as uvicorn, and check the card at the well-known path.

## 95: How do you call a remote A2A agent from an ADK agent?

Create a `RemoteA2aAgent` with the URL of the remote agent card, then use it as a sub-agent. The local model can transfer to it like any other sub-agent. The remote agent keeps its own tools and state, and only the messages cross the network.

## 96: How do you handle several users on one server?

Give every request its own `user_id` and `session_id`, and use the same `app_name` for the app. The session service keeps each user's history and `user:` state apart. Never reuse a session id across users, because the state would leak between them.

## 97: How do you limit cost in a multi-step agent?

Set `max_iterations` on loops, limit the number of sub-agents and tools, and use a smaller model for simple routing steps. Keep instructions short and trim large tool outputs before they go back to the model. Track token counts in the traces to find the expensive steps.

## 98: When should you use a workflow agent instead of an LLM-driven agent?

Use a workflow agent when the order of steps is fixed, such as "fetch, check, then write". It is cheaper, easier to test and always runs the same path. Use an LLM-driven agent with transfers or tools when the model must decide the next step from the user's request.

## 99: How do you reset a conversation?

Create a new session with a new `session_id` for the same user. The old session stays in storage, and the new one starts with empty state. Use `user:` keys for anything that should carry over, and copy only the values you need into the new session.

## 100: What should you check before moving an ADK agent to production?

Check the session and artifact services (not in-memory), the model auth, retries and timeouts, the tool permissions, the loop limits, the logging and redaction, and the eval suite in CI. Run the agent through `adk web` or an eval set on the same model version you will deploy, because outputs can change between versions.

# Advanced Questions (101-150)

## 101: What fields does an ADK Event carry?

An event has an `author` (the agent name or `user`), an `invocation_id`, an `id`, a `timestamp`, and `content` (the parts of the message). It also has `actions`, which can hold a `state_delta` for state changes, a `transfer_to_agent` target, an `escalate` flag, and artifact deltas. `partial` marks streamed chunks that are not final.

## 102: How does a state change from a tool reach the session?

The tool writes to `tool_context.state`, and the context records the change as a `state_delta` in the event's actions. The runner applies the delta when it saves the event to the session. Other agents see the change from that point on, and a tool that never returns a successful event does not commit its change.

## 103: What happens inside the runner loop for one user message?

The runner loads the session, appends the user event, and calls the root agent. The agent builds the request from its instruction, history and state, and calls the model. Each function call runs its tool, the results are added as events, and the loop continues until the model gives a final reply or a transfer happens. Every event is appended to the session before it is yielded.

## 104: What does include_contents control?

It is an `LlmAgent` setting that decides how much history the model sees. With the default, the agent gets the conversation history for its branch. Setting it to `none` gives only the current input, which is useful for a stateless helper or a classifier that should not be biased by earlier turns.

## 105: What is the difference between instruction and static_instruction?

`instruction` can contain state placeholders and is filled in on every call, so its text can change between turns. `static_instruction` is the part that never changes, which lets the platform cache it. Put the stable rules in the static part and the per-user values in the dynamic part to keep prompt caching effective.

## 106: What does a custom session service need to implement?

It must create, get, list and delete sessions, and it must append events. Appending an event is where the state delta is applied, so the implementation has to save the events and the new state together. If the storage writes them separately, a crash can leave the state and events out of step.

## 107: How do you scale session storage across many servers?

Use a shared database such as Postgres or Vertex AI sessions, so any server can load any session. Avoid in-memory sessions and sticky routing as the main design, because a server restart or a scale-in event would lose the conversation. Keep events small, since every turn reloads the history.

## 108: What is the cost of memory retrieval?

Each memory search adds a tool call, a query to the memory store, and more text in the model context. Retrieving too many memories increases the token cost and can confuse the model with stale facts. Limit the number of results and store only facts that will be useful later.

## 109: How does ADK handle credentials for tools?

Tools that call protected APIs can use an authentication configuration that describes the scheme, such as OAuth 2.0. ADK can pause the run to ask the user to sign in, then store the credential for the session. Keep long-lived secrets out of state and out of prompts, and read them from a secret manager inside the tool.

## 110: Why is prompt injection a risk for agents with tools?

Tool results and fetched pages can contain text that tells the model to ignore its rules or call another tool. Because the model reads everything in its context, injected text can trigger real actions. Limit which tools the agent has, check tool arguments in callbacks, and require confirmation before risky actions.

## 111: How do you apply least privilege to MCP tools?

Give each agent only the MCP tools it needs, using a tool filter. Run the MCP server with a service account or token that has read-only access where possible. Use separate servers for read and write operations, so a read-only agent never gets write tools.

## 112: How does ADK 2.0 change the workflow model?

ADK 2.0 adds a graph-based workflow runtime. Agents and workflow nodes run as nodes in a graph, so you can express branching, loops and joins as graph edges. The 1.x workflow agents still exist, but the graph runtime is the newer way to build deterministic flows. Check the 2.0 docs for the exact node and edge APIs before you use them.

## 113: What does it mean that BaseAgent now subclasses BaseNode in 2.0?

It means every agent is also a graph node, so an agent can be placed directly inside a workflow graph. Code that treated an agent as a standalone executor may need changes. Read the migration notes for the agent API and the event model before you upgrade a 1.x project.

## 114: What should you check when moving session data from 1.x to 2.0?

The event schema changed, so a database table built for 1.x may reject 2.0 events. If your session service maps events to explicit columns, add the new fields in a migration. If it stores events as JSON blobs, the schema may not need changes. Back up the data, test with a copy, and keep the old version able to read the data during the switch.

## 115: How do you handle partial events in a web UI?

Show partial text as it arrives, keyed by the invocation id, and replace it when the final event comes in. Do not write partial events to the database as the answer, or the history will contain fragments. Handle a dropped connection by reloading the session, which holds the saved final events.

## 116: How do you cancel a run that is taking too long?

Each run is an async generator, so cancel it through the task that consumes it, or wrap the consumer in `asyncio.wait_for`. Cancellation stops new model and tool calls, but a tool that already started may still finish. Make tools safe to stop, and record partial progress in state when a cancelled run must resume.

## 117: Why does tool idempotency matter in agents?

Retries and model mistakes can call the same tool twice. A payment or an email sent twice is a real problem. Give write tools an idempotency key, such as an order id, and return the existing result on a repeat call.

## 118: Should you evaluate the final answer or the tool trajectory?

Evaluate both. The trajectory shows whether the agent took the correct path, and the final answer shows whether the result is right. An agent can give the right answer by the wrong path, which fails later when the data changes. Use an LLM judge for open-ended answers, and exact checks for facts you can compare directly.

## 119: How do you run evals in continuous integration?

Keep the eval sets in the repo, run `adk eval` or the pytest evaluator on every change to prompts, tools or models, and fail the build when a score drops below the threshold. Run the evals on a fixed model version to reduce noise. Store the scores over time so you can see trends.

## 120: How do you measure cost and latency for an agent?

Use the OpenTelemetry spans from ADK to get the time and token count of each model and tool call. Sum them per invocation to get the cost of one user request. Watch the p95 latency and the number of model calls per request, because loops and transfers often cause the spikes.

## 121: How does Agent Engine handle sessions and memory?

Agent Engine provides managed sessions and a memory service, so you do not run the database yourself. Scaling, storage and retention are managed for you. Check the quotas and data location settings for your project before you store user data there.

## 122: What is an agent card in A2A?

An agent card is a JSON document that describes an agent: its name, description, URL, skills, and supported input and output modes. Clients read it to find out what the agent can do before they send a task. ADK builds the card from the agent definition, so keep the name and description accurate.

## 123: How do you version an agent that other teams call through A2A?

Treat the agent card and the skills as a public contract. Add new skills without removing old ones, or publish a new agent URL for a breaking change. Keep the old endpoint running until the callers move over.

## 124: How do you prevent infinite loops between agents?

Set `max_iterations` on loops, limit transfer depth in the instructions, and track the number of invocations in state. Add a callback that stops the run when the same agent is called too many times. Test the agent with inputs that try to make it bounce between two specialists.

## 125: What is lost when an agent transfers to a sub-agent?

The sub-agent gets the conversation history that its `include_contents` setting allows, and it does not see the parent's private reasoning. Context that the parent collected in a tool result stays only where the sub-agent can read it, which is usually state. Pass the key facts in state with `output_key` or a state write, so the handoff does not lose them.

## 126: How do you avoid state key collisions in a ParallelAgent?

Give each branch its own `output_key` with a prefix that names the branch, such as `research_news` and `research_papers`. Read the keys in a later agent and merge them there. Never let two branches write the same key, because the order of the writes is not fixed.

## 127: How do you test memory-based behavior?

Seed the memory store with known facts, run a session that should use them, and check that the agent called the memory tool and used the result. Also test a session where the memory should not apply, so the agent does not invent a link. Keep these cases in the eval set.

## 128: How do you roll out a new agent version without breaking users?

Deploy the new version next to the old one, route a small share of sessions to it, and compare eval scores and error rates. Keep sessions on the version that started them when the data formats differ. Roll forward when the metrics hold, and roll back by routing traffic back.

## 129: How do you handle rate limits from the model API?

Turn on retries with backoff through the HTTP retry options, and cap the number of concurrent runs per user and per project. For bursts, queue requests rather than sending them all at once. Watch the quota errors in the traces, so you can ask for more quota before users notice.

## 130: How do you add a fallback model?

Wrap the primary and fallback models in a callback or a small router agent. When the primary call fails with a non-retryable error, the callback retries with the fallback model. Log which model answered, because answer quality and cost differ between them.

## 131: How does structured output compare with tool calling?

Structured output forces one JSON shape, which is simple to parse, but it limits what the model can do on that turn. Tool calling lets the model take several actions and then answer in free text. Use structured output for the last step, and tools for the steps that do work.

## 132: How do you add human approval before a sensitive action?

Put the action in a tool and make the tool pause the run until a person approves it. ADK supports tool confirmation flows for this. In the meantime, store the pending request in state, and resume the run with the decision when the person responds. Check the current API for confirmation in your SDK version before you rely on it.

## 133: How do you pass user credentials to an MCP server?

Send them as headers in the connection parameters, built from the request's user context when the toolset is created. Use short-lived tokens, and do not put the user's token into the prompt or the state dictionary that the model can read. Rotate the tokens and log the requests on the server side.

## 134: How do you keep tenants isolated in one ADK deployment?

Use a separate `app_name` for each tenant or a strict check on the `user_id` that belongs to the tenant. Store memory and artifacts under keys that include the tenant id. Test the isolation with two users to make sure one cannot read the other's sessions.

## 135: How do you keep long sessions within the context window?

Limit how much history each agent receives with `include_contents`, summarize old turns into state, and drop large tool results once they are used. Keep the instruction short and move reference data into artifacts that a tool reads on demand. Track the token count per turn to catch growth early.

## 136: How do you make agent tests repeatable?

Set a low temperature, mock the model in unit tests, and pin the model version. Compare outputs with a judge or with exact checks on structured fields rather than on the full text. Accept a small range of wording in the response match, and fail hard on the trajectory.

## 137: How do you mock a model response with a callback?

Return an `LlmResponse` from `before_model_callback`. ADK uses that response as if the model had produced it, so the rest of the run (tool calls, transfers, events) still works. This is useful for testing the flow of a multi-agent system without network calls.

```python
from google.adk.models import LlmResponse
from google.genai import types


def fake_model(callback_context, llm_request):
    return LlmResponse(
        content=types.Content(role="model", parts=[types.Part(text="Sunny.")])
    )


agent = LlmAgent(
    name="tester",
    model="gemini-2.5-flash",
    instruction="Answer briefly.",
    before_model_callback=fake_model,
)
```

## 138: How do you reduce latency in a multi-agent flow?

Run independent steps in a `ParallelAgent`, use smaller and faster models for routing and classification, and trim the tool outputs that the model must read. Avoid a transfer when a tool call is enough, because each transfer is another model round trip. Measure the span times to find the slow step before changing anything.

## 139: How would you design a customer support agent in ADK?

Use a triage agent with a clear description for each specialist, such as billing, shipping and technical support. Each specialist has only its own tools, with read-only access to orders and a separate write tool that asks for confirmation. Keep the user profile in `user:` state, the case in session state, and the attachments as artifacts. Add evals for the common cases and an escalation path to a human.

## 140: How would you build a research pipeline with workflow agents?

Use a `SequentialAgent` as the top level. Inside it, a `ParallelAgent` runs one search agent per source, each with its own `output_key`. A `LoopAgent` with a reviewer and a writer refines the draft, and the reviewer sets `escalate` when the draft meets the bar. Set `max_iterations` on the loop and eval the final report.

## 141: How do you keep personal data out of logs and traces?

Redact in the callbacks before the data reaches the trace. Use `before_model_callback` and `after_model_callback` to mask emails, phone numbers and ids. Avoid putting raw personal data in tool arguments that the tracer records, and set a retention policy on the traces.

## 142: How do you choose between ADK and other agent frameworks?

ADK fits teams that want the Google Cloud path, Agent Engine, Gemini, A2A and the built-in eval and dev UI. LangGraph fits graph-first designs with explicit state machines. The OpenAI Agents SDK fits teams already on OpenAI models. Compare the model support, the deployment target, the tracing and the team's language before you pick one.

## 143: How do you handle a server with hundreds of MCP tools?

Filter the tools to the few the agent needs, split the work across several agents with their own tool sets, and use `AgentTool` or transfers to route. Large tool lists raise the token cost and make the model pick the wrong tool. Measure the tool selection accuracy in the evals after each change.

## 144: How do you run a long job that outlasts one request?

Start the job from a tool that writes a job record to state or a database and returns a job id. A separate worker runs the job and saves results as artifacts. The agent checks the job status in later turns, so no single run has to stay open.

## 145: How do you debug a LoopAgent that never exits?

Check whether the reviewer ever sets `escalate`, and test its instruction with a draft that should pass. Look at the trace to see the review result on each iteration. Keep `max_iterations` low while debugging, so the run stops quickly, and log the reason each iteration continued.

## 146: What goes wrong with InMemorySessionService behind a load balancer?

Each server has its own memory, so a follow-up message sent to another server finds no session and fails. Sticky sessions hide the problem until a server restarts or scales in. Use a shared session service, such as a database, so any server can serve any turn.

## 147: Why would the wrong sub-agent receive a request?

The model picks the sub-agent from the names and descriptions, so vague or overlapping descriptions cause wrong transfers. Check each description, make them distinct, and state the scope of each agent. Add eval cases for the borderline requests and watch the trajectory scores.

## 148: How do transfers compare with AgentTool calls for cost?

A transfer ends the parent's turn and starts the child with its own model call, which can be cheaper when the child answers the user directly. An AgentTool call adds a nested run and returns the result to the parent, which then makes another model call to write the reply. Count the model calls per request in the traces, and pick the pattern with fewer calls for the flow.

## 149: How do you pin ADK versions safely?

Pin the exact `google-adk` version in your lock file or requirements, and read the release notes before each upgrade. Pin the 1.x line with `google-adk~=1.0` if you are not ready for 2.x. Run the evals and the session migration tests on the new version in staging first.

## 150: How do you authenticate an ADK agent to Gemini in production?

On Google Cloud, use a service account attached to the runtime, such as Cloud Run or Agent Engine, and set `GOOGLE_GENAI_USE_VERTEXAI=TRUE` with the project and location. Grant that account only the Vertex AI role it needs. Keep API keys out of the image, and rotate any key that you used for local development.
