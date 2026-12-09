# Pydantic AI Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers for Pydantic AI: 50 easy, 50 moderate and 50 advanced. The answers target the 2.x releases of the `pydantic-ai` Python package, the latest line at the time of writing. Code examples are in Python.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Pydantic AI?](#1-what-is-pydantic-ai)
- [2: How do you install Pydantic AI?](#2-how-do-you-install-pydantic-ai)
- [3: What is an Agent in Pydantic AI?](#3-what-is-an-agent-in-pydantic-ai)
- [4: How do you pick a model for an agent?](#4-how-do-you-pick-a-model-for-an-agent)
- [5: What is the difference between run and run_sync?](#5-what-is-the-difference-between-run-and-run_sync)
- [6: Where is the answer stored after a run?](#6-where-is-the-answer-stored-after-a-run)
- [7: What is the difference between instructions and a system prompt?](#7-what-is-the-difference-between-instructions-and-a-system-prompt)
- [8: What is output_type and what is its default?](#8-what-is-output_type-and-what-is-its-default)
- [9: How do you get structured output from an agent?](#9-how-do-you-get-structured-output-from-an-agent)
- [10: What is deps_type and how do you pass dependencies?](#10-what-is-deps_type-and-how-do-you-pass-dependencies)
- [11: How do you register a tool on an agent?](#11-how-do-you-register-a-tool-on-an-agent)
- [12: Why do tool docstrings matter?](#12-why-do-tool-docstrings-matter)
- [13: What is RunContext?](#13-what-is-runcontext)
- [14: What is ModelRetry and when do you raise it?](#14-what-is-modelretry-and-when-do-you-raise-it)
- [15: How do you continue a conversation with an agent?](#15-how-do-you-continue-a-conversation-with-an-agent)
- [16: How do you read token usage for a run?](#16-how-do-you-read-token-usage-for-a-run)
- [17: What are UsageLimits?](#17-what-are-usagelimits)
- [18: How do you set model parameters such as temperature?](#18-how-do-you-set-model-parameters-such-as-temperature)
- [19: How do you stream text from an agent?](#19-how-do-you-stream-text-from-an-agent)
- [20: Is an Agent object safe to share across requests?](#20-is-an-agent-object-safe-to-share-across-requests)
- [21: What is an output validator?](#21-what-is-an-output-validator)
- [22: Which model providers does Pydantic AI support?](#22-which-model-providers-does-pydantic-ai-support)
- [23: What is Logfire in the Pydantic AI ecosystem?](#23-what-is-logfire-in-the-pydantic-ai-ecosystem)
- [24: Do you need Logfire to use Pydantic AI?](#24-do-you-need-logfire-to-use-pydantic-ai)
- [25: How does a tool call get into the model's answer?](#25-how-does-a-tool-call-get-into-the-models-answer)
- [26: What does the Agent constructor accept besides the model?](#26-what-does-the-agent-constructor-accept-besides-the-model)
- [27: What is a tool that returns a non-string value sent back as?](#27-what-is-a-tool-that-returns-a-non-string-value-sent-back-as)
- [28: How do you pass an image or file to a model?](#28-how-do-you-pass-an-image-or-file-to-a-model)
- [29: What does a run return when you use run_sync?](#29-what-does-a-run-return-when-you-use-run_sync)
- [30: How do you give a tool a different name or description?](#30-how-do-you-give-a-tool-a-different-name-or-description)
- [31: What does the retries argument control?](#31-what-does-the-retries-argument-control)
- [32: Can an agent call another agent?](#32-can-an-agent-call-another-agent)
- [33: What is a common mistake with deps?](#33-what-is-a-common-mistake-with-deps)
- [34: How do you check which model an agent uses?](#34-how-do-you-check-which-model-an-agent-uses)
- [35: What does result.all_messages() contain?](#35-what-does-resultall_messages-contain)
- [36: What is the role of the message history type?](#36-what-is-the-role-of-the-message-history-type)
- [37: How do you print tool calls made during a run?](#37-how-do-you-print-tool-calls-made-during-a-run)
- [38: What is the difference between a plain tool and a toolset?](#38-what-is-the-difference-between-a-plain-tool-and-a-toolset)
- [39: What does FunctionModel do?](#39-what-does-functionmodel-do)
- [40: What is TestModel?](#40-what-is-testmodel)
- [41: How do you stop tests from calling a real model by accident?](#41-how-do-you-stop-tests-from-calling-a-real-model-by-accident)
- [42: What is a run in Pydantic AI?](#42-what-is-a-run-in-pydantic-ai)
- [43: What is the typed API for agents?](#43-what-is-the-typed-api-for-agents)
- [44: Why do people like Pydantic AI for FastAPI apps?](#44-why-do-people-like-pydantic-ai-for-fastapi-apps)
- [45: What does the name pydantic-graph refer to?](#45-what-does-the-name-pydantic-graph-refer-to)
- [46: What does the agent do when the model returns text instead of calling the output tool?](#46-what-does-the-agent-do-when-the-model-returns-text-instead-of-calling-the-output-tool)
- [47: What is the default Python version requirement?](#47-what-is-the-default-python-version-requirement)
- [48: How do you run an agent from a script with a timeout?](#48-how-do-you-run-an-agent-from-a-script-with-a-timeout)
- [49: What is the difference between a tool error and a model error?](#49-what-is-the-difference-between-a-tool-error-and-a-model-error)
- [50: What is one good first project to build with Pydantic AI?](#50-what-is-one-good-first-project-to-build-with-pydantic-ai)

### Moderate Questions (51-100)

- [51: How do you build a system prompt from deps at run time?](#51-how-do-you-build-a-system-prompt-from-deps-at-run-time)
- [52: What is the difference between system_prompt and instructions when you pass a dynamic function?](#52-what-is-the-difference-between-system_prompt-and-instructions-when-you-pass-a-dynamic-function)
- [53: How do you control the number of retries for a single tool?](#53-how-do-you-control-the-number-of-retries-for-a-single-tool)
- [54: How does the tool's ctx.retry counter help?](#54-how-does-the-tools-ctxretry-counter-help)
- [55: What is output_type when you want the model to return either text or a structured result?](#55-what-is-output_type-when-you-want-the-model-to-return-either-text-or-a-structured-result)
- [56: What are ToolOutput, NativeOutput, and PromptedOutput?](#56-what-are-tooloutput-nativeoutput-and-promptedoutput)
- [57: Why would you pick ToolOutput over the default?](#57-why-would-you-pick-tooloutput-over-the-default)
- [58: How do you validate an output with access to deps?](#58-how-do-you-validate-an-output-with-access-to-deps)
- [59: What is a toolset?](#59-what-is-a-toolset)
- [60: How do you group functions into a reusable toolset?](#60-how-do-you-group-functions-into-a-reusable-toolset)
- [61: How do you avoid tool name clashes when you combine toolsets?](#61-how-do-you-avoid-tool-name-clashes-when-you-combine-toolsets)
- [62: What does a filtered toolset let you do?](#62-what-does-a-filtered-toolset-let-you-do)
- [63: How do you require human approval before a tool runs?](#63-how-do-you-require-human-approval-before-a-tool-runs)
- [64: What does the MCP support look like?](#64-what-does-the-mcp-support-look-like)
- [65: How do you start a local MCP server from an agent?](#65-how-do-you-start-a-local-mcp-server-from-an-agent)
- [66: Why use async with agent in the MCP example?](#66-why-use-async-with-agent-in-the-mcp-example)
- [67: What is the difference between run_stream and run_stream_events?](#67-what-is-the-difference-between-run_stream-and-run_stream_events)
- [68: What is agent.iter used for?](#68-what-is-agentiter-used-for)
- [69: What is an event stream handler?](#69-what-is-an-event-stream-handler)
- [70: How do you test an agent without calling a real model?](#70-how-do-you-test-an-agent-without-calling-a-real-model)
- [71: What does TestModel call_tools do?](#71-what-does-testmodel-call_tools-do)
- [72: How do you control the exact text TestModel returns?](#72-how-do-you-control-the-exact-text-testmodel-returns)
- [73: When do you write a FunctionModel instead of TestModel?](#73-when-do-you-write-a-functionmodel-instead-of-testmodel)
- [74: What is agent.override useful for in tests?](#74-what-is-agentoverride-useful-for-in-tests)
- [75: What is capture_run_messages?](#75-what-is-capture_run_messages)
- [76: How do you turn on Logfire tracing for an agent?](#76-how-do-you-turn-on-logfire-tracing-for-an-agent)
- [77: What do you see in a Logfire trace for an agent run?](#77-what-do-you-see-in-a-logfire-trace-for-an-agent-run)
- [78: How do you handle a provider error such as a rate limit?](#78-how-do-you-handle-a-provider-error-such-as-a-rate-limit)
- [79: What does UnexpectedModelBehavior mean?](#79-what-does-unexpectedmodelbehavior-mean)
- [80: How do you fall back to a second model when the first one fails?](#80-how-do-you-fall-back-to-a-second-model-when-the-first-one-fails)
- [81: How do you set the API key and base URL for a provider?](#81-how-do-you-set-the-api-key-and-base-url-for-a-provider)
- [82: How do you save message history between requests in a web app?](#82-how-do-you-save-message-history-between-requests-in-a-web-app)
- [83: What does a history processor do?](#83-what-does-a-history-processor-do)
- [84: How do you stream a partial structured output?](#84-how-do-you-stream-a-partial-structured-output)
- [85: What is the difference between stream_text and stream_output?](#85-what-is-the-difference-between-stream_text-and-stream_output)
- [86: How does a tool access the usage of the run so far?](#86-how-does-a-tool-access-the-usage-of-the-run-so-far)
- [87: What is a delegation pattern with two agents?](#87-what-is-a-delegation-pattern-with-two-agents)
- [88: Why pass usage=ctx.usage when you delegate?](#88-why-pass-usagectxusage-when-you-delegate)
- [89: How do you test a tool that reads from deps?](#89-how-do-you-test-a-tool-that-reads-from-deps)
- [90: What is pydantic-evals used for?](#90-what-is-pydantic-evals-used-for)
- [91: What is an evaluator in pydantic-evals?](#91-what-is-an-evaluator-in-pydantic-evals)
- [92: Why run evals when you already have unit tests?](#92-why-run-evals-when-you-already-have-unit-tests)
- [93: How do you pass a timeout or model setting to only one run?](#93-how-do-you-pass-a-timeout-or-model-setting-to-only-one-run)
- [94: How do you limit the total number of tool calls in a run?](#94-how-do-you-limit-the-total-number-of-tool-calls-in-a-run)
- [95: What is the cost of a run with many tool calls?](#95-what-is-the-cost-of-a-run-with-many-tool-calls)
- [96: How do you add a custom HTTP client for a provider?](#96-how-do-you-add-a-custom-http-client-for-a-provider)
- [97: How do you use Pydantic AI with a web framework such as Django?](#97-how-do-you-use-pydantic-ai-with-a-web-framework-such-as-django)
- [98: What is an agent name used for?](#98-what-is-an-agent-name-used-for)
- [99: What does the output of run_sync look like when a tool is deferred?](#99-what-does-the-output-of-run_sync-look-like-when-a-tool-is-deferred)
- [100: What is a good way to organize agent code in a real project?](#100-what-is-a-good-way-to-organize-agent-code-in-a-real-project)

### Advanced Questions (101-150)

- [101: How does an agent run work internally?](#101-how-does-an-agent-run-work-internally)
- [102: How does Pydantic AI turn a Python function into a tool schema?](#102-how-does-pydantic-ai-turn-a-python-function-into-a-tool-schema)
- [103: What does strict mode mean for tool schemas?](#103-what-does-strict-mode-mean-for-tool-schemas)
- [104: How does the agent handle parallel tool calls?](#104-how-does-the-agent-handle-parallel-tool-calls)
- [105: What makes a tool safe to run in a retry loop?](#105-what-makes-a-tool-safe-to-run-in-a-retry-loop)
- [106: What is durable execution in Pydantic AI?](#106-what-is-durable-execution-in-pydantic-ai)
- [107: What rule must durable workflow code follow?](#107-what-rule-must-durable-workflow-code-follow)
- [108: How do durable tools differ from normal tools in a durable agent?](#108-how-do-durable-tools-differ-from-normal-tools-in-a-durable-agent)
- [109: What is pydantic-graph and how does it differ from an agent?](#109-what-is-pydantic-graph-and-how-does-it-differ-from-an-agent)
- [110: How do you define shared state in a pydantic-graph workflow?](#110-how-do-you-define-shared-state-in-a-pydantic-graph-workflow)
- [111: How does pydantic-graph persist workflow progress?](#111-how-does-pydantic-graph-persist-workflow-progress)
- [112: How do you draw a pydantic-graph workflow?](#112-how-do-you-draw-a-pydantic-graph-workflow)
- [113: How does pydantic-evals handle nondeterministic model output?](#113-how-does-pydantic-evals-handle-nondeterministic-model-output)
- [114: What is an LLM judge evaluator and what are its risks?](#114-what-is-an-llm-judge-evaluator-and-what-are-its-risks)
- [115: How do you keep evals from becoming flaky in CI?](#115-how-do-you-keep-evals-from-becoming-flaky-in-ci)
- [116: How do you test a custom model class?](#116-how-do-you-test-a-custom-model-class)
- [117: How does a custom model differ from FunctionModel?](#117-how-does-a-custom-model-differ-from-functionmodel)
- [118: What are model profiles?](#118-what-are-model-profiles)
- [119: How would you handle a prompt injection attack that reaches a tool?](#119-how-would-you-handle-a-prompt-injection-attack-that-reaches-a-tool)
- [120: Why should deps hold authentication data and not the prompt?](#120-why-should-deps-hold-authentication-data-and-not-the-prompt)
- [121: How do you scale agents to many concurrent requests?](#121-how-do-you-scale-agents-to-many-concurrent-requests)
- [122: How do you handle provider rate limits in a high-volume app?](#122-how-do-you-handle-provider-rate-limits-in-a-high-volume-app)
- [123: What does an OpenTelemetry span for a model call usually record?](#123-what-does-an-opentelemetry-span-for-a-model-call-usually-record)
- [124: Why would you disable message content in traces?](#124-why-would-you-disable-message-content-in-traces)
- [125: What is the cost of a large context in a long conversation?](#125-what-is-the-cost-of-a-large-context-in-a-long-conversation)
- [126: How would you design a multi-agent system with a supervisor?](#126-how-would-you-design-a-multi-agent-system-with-a-supervisor)
- [127: What are the trade-offs between one agent with many tools and many agents?](#127-what-are-the-trade-offs-between-one-agent-with-many-tools-and-many-agents)
- [128: How do you limit the blast radius of an agent that calls write tools?](#128-how-do-you-limit-the-blast-radius-of-an-agent-that-calls-write-tools)
- [129: How do you structure a custom loop with agent.iter for human-in-the-loop checks?](#129-how-do-you-structure-a-custom-loop-with-agentiter-for-human-in-the-loop-checks)
- [130: What happens to pending approvals if the server restarts?](#130-what-happens-to-pending-approvals-if-the-server-restarts)
- [131: How does Pydantic AI decide between output modes when a model supports several?](#131-how-does-pydantic-ai-decide-between-output-modes-when-a-model-supports-several)
- [132: What are the failure modes of prompted output?](#132-what-are-the-failure-modes-of-prompted-output)
- [133: How do you write an output validator that calls another model?](#133-how-do-you-write-an-output-validator-that-calls-another-model)
- [134: What is the risk of a validator that makes a slow network call?](#134-what-is-the-risk-of-a-validator-that-makes-a-slow-network-call)
- [135: How do you stream results to a browser with server-sent events?](#135-how-do-you-stream-results-to-a-browser-with-server-sent-events)
- [136: How do you handle cancellation of a streaming run?](#136-how-do-you-handle-cancellation-of-a-streaming-run)
- [137: What is a safe way to version prompts?](#137-what-is-a-safe-way-to-version-prompts)
- [138: How do evals measure a change in model version?](#138-how-do-evals-measure-a-change-in-model-version)
- [139: What are experiments in pydantic-evals used for?](#139-what-are-experiments-in-pydantic-evals-used-for)
- [140: How do you keep private test data out of eval reports?](#140-how-do-you-keep-private-test-data-out-of-eval-reports)
- [141: Why is TestModel not enough for a streaming feature?](#141-why-is-testmodel-not-enough-for-a-streaming-feature)
- [142: How do you test that a durable workflow resumes after a crash?](#142-how-do-you-test-that-a-durable-workflow-resumes-after-a-crash)
- [143: What is the main risk of retrying a failed model request?](#143-what-is-the-main-risk-of-retrying-a-failed-model-request)
- [144: How do you decide when to use pydantic-graph instead of a plain agent?](#144-how-do-you-decide-when-to-use-pydantic-graph-instead-of-a-plain-agent)
- [145: How do you migrate an app from an older Pydantic AI release to a newer one?](#145-how-do-you-migrate-an-app-from-an-older-pydantic-ai-release-to-a-newer-one)
- [146: What is the importance of a stable output schema for downstream services?](#146-what-is-the-importance-of-a-stable-output-schema-for-downstream-services)
- [147: How do you handle very long tool outputs?](#147-how-do-you-handle-very-long-tool-outputs)
- [148: Why is the Agent object often defined at module level, and when is that a problem?](#148-why-is-the-agent-object-often-defined-at-module-level-and-when-is-that-a-problem)
- [149: How would you design the observability for an agent in production?](#149-how-would-you-design-the-observability-for-an-agent-in-production)
- [150: What trade-offs do you consider when choosing Pydantic AI for a new project?](#150-what-trade-offs-do-you-consider-when-choosing-pydantic-ai-for-a-new-project)

---

# Easy Questions (1-50)

## 1: What is Pydantic AI?

Pydantic AI is a Python agent framework from the team behind Pydantic. It helps you build LLM-powered apps with typed inputs, typed outputs, tools, and a model-agnostic interface. It uses Pydantic models for validation, so the data you get back from a model is checked like any other Python data.

## 2: How do you install Pydantic AI?

Install the package with pip or uv. The full package pulls in the common provider SDKs. A slim install lets you add only the providers you need.

```bash
pip install pydantic-ai
# or install only the OpenAI provider
pip install "pydantic-ai-slim[openai]"
```

## 3: What is an Agent in Pydantic AI?

An `Agent` is the main object. It holds the model, the instructions or system prompt, the output type, the tools, and optionally the dependencies type. You create it once, usually at module level, and call it many times. The agent itself does not store conversation state between runs.

## 4: How do you pick a model for an agent?

You pass a model string in the form `provider:model-name`, or a model object from `pydantic_ai.models`. The string form is the shortest way to start. Swap the model name for one your account supports.

```python
from pydantic_ai import Agent

agent = Agent('openai:gpt-4o', instructions='Answer in one sentence.')
result = agent.run_sync('What is Pydantic AI?')
print(result.output)
```

## 5: What is the difference between run and run_sync?

`run` is a coroutine, so you `await` it inside async code. `run_sync` blocks until the run finishes and is meant for scripts and plain synchronous code. Both return a result object with the same fields.

```python
import asyncio
from pydantic_ai import Agent

agent = Agent('openai:gpt-4o')

async def main():
    result = await agent.run('Say hello.')
    print(result.output)

asyncio.run(main())
```

## 6: Where is the answer stored after a run?

The final value is on `result.output`. In older 0.x and early 1.x code you may see `result.data`, which was renamed to `output`. New code should use `output`.

## 7: What is the difference between instructions and a system prompt?

Both give the model standing guidance for a run. You pass `instructions` to the constructor or set them with `@agent.instructions`. A system prompt is set with `system_prompt=` or `@agent.system_prompt`. The main practical difference is history: system prompt parts stay in the message history that you pass to the next run, while instructions are evaluated again for each run.

## 8: What is output_type and what is its default?

`output_type` tells the agent what type the final answer should have. The default is `str`. You can set it to a Pydantic model, a list of types, a union, or a function-based output marker, and the framework validates the model's answer against it.

## 9: How do you get structured output from an agent?

Set `output_type` to a Pydantic model. The agent returns an instance of that model in `result.output`, with fields already validated and typed.

```python
from pydantic import BaseModel
from pydantic_ai import Agent

class CityInfo(BaseModel):
    city: str
    country: str
    population: int

agent = Agent('openai:gpt-4o', output_type=CityInfo)
result = agent.run_sync('Tell me about Tbilisi.')
print(result.output.city, result.output.population)
```

## 10: What is deps_type and how do you pass dependencies?

`deps_type` declares the type of the dependency object the agent expects, such as a dataclass that holds a database client or the current user. You pass an instance with `deps=` on each run. Tools and system prompt functions read it through `RunContext`.

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext

@dataclass
class MyDeps:
    user_name: str

agent = Agent('openai:gpt-4o', deps_type=MyDeps)

@agent.system_prompt
def greet_user(ctx: RunContext[MyDeps]) -> str:
    return f'The user is called {ctx.deps.user_name}.'

result = agent.run_sync('Hi there!', deps=MyDeps(user_name='Ana'))
```

## 11: How do you register a tool on an agent?

Use the `@agent.tool` decorator for tools that need `RunContext`, with the context as the first parameter. Use `@agent.tool_plain` for tools that need no context. The framework reads the function signature and docstring to build the tool schema sent to the model.

```python
from pydantic_ai import Agent

agent = Agent('openai:gpt-4o')

@agent.tool_plain
def add(a: int, b: int) -> int:
    """Add two whole numbers."""
    return a + b
```

## 12: Why do tool docstrings matter?

The model reads the docstring as the tool description. Pydantic AI also reads parameter descriptions from the docstring when the format is recognized. A clear docstring helps the model pick the right tool and fill in the arguments correctly.

## 13: What is RunContext?

`RunContext` is a generic object that a tool or dynamic prompt function receives as its first argument. It gives access to `ctx.deps`, the usage so far, the message history, and details about the current tool call. The type parameter, such as `RunContext[MyDeps]`, sets the type of `ctx.deps`.

## 14: What is ModelRetry and when do you raise it?

`ModelRetry` tells the agent that a tool call or output was wrong and the model should try again. The message you pass goes back to the model. Use it for bad input, not for system failures such as a network outage.

```python
from pydantic_ai import Agent, ModelRetry

agent = Agent('openai:gpt-4o')

@agent.tool_plain
def lookup_order(order_id: str) -> str:
    """Look up an order by its ID."""
    if not order_id.startswith('ORD-'):
        raise ModelRetry('Order IDs start with ORD-. Ask the user for the correct ID.')
    return f'Order {order_id} has shipped.'
```

## 15: How do you continue a conversation with an agent?

Pass the messages from the previous run to the next one with `message_history`. `result.all_messages()` returns the full list, including tool calls and responses.

```python
first = agent.run_sync('My name is Ana.')
second = agent.run_sync('What is my name?', message_history=first.all_messages())
print(second.output)
```

## 16: How do you read token usage for a run?

Call `result.usage()`. It returns a usage object with fields such as `input_tokens` and `output_tokens`. Use it for logging and cost tracking.

```python
result = agent.run_sync('Hello')
usage = result.usage()
print(usage.input_tokens, usage.output_tokens)
```

## 17: What are UsageLimits?

`UsageLimits` sets caps on a run, such as the number of model requests, tool calls, or total tokens. You pass it with `usage_limits=` on the run. When a limit is hit, the framework raises `UsageLimitExceeded`, which stops runaway loops and surprise bills.

```python
from pydantic_ai import UsageLimits

result = agent.run_sync(
    'Summarize this text.',
    usage_limits=UsageLimits(request_limit=5, total_tokens_limit=10_000),
)
```

## 18: How do you set model parameters such as temperature?

Pass `model_settings` as a dictionary with keys such as `temperature` and `max_tokens`. You can set it on the constructor for every run, or on a single run to override it.

```python
result = agent.run_sync('Write a slogan for a bakery.', model_settings={'temperature': 0.2})
```

## 19: How do you stream text from an agent?

Use `agent.run_stream` as an async context manager, then iterate over `result.stream_text()`. Set `delta=True` to get only the new characters on each step.

```python
import asyncio
from pydantic_ai import Agent

agent = Agent('openai:gpt-4o')

async def main():
    async with agent.run_stream('Write a short poem about rain.') as result:
        async for text in result.stream_text(delta=True):
            print(text, end='', flush=True)

asyncio.run(main())
```

## 20: Is an Agent object safe to share across requests?

Yes, as long as you keep per-request data in `deps` and per-conversation data in `message_history`. The agent holds configuration only, so one module-level instance can serve many concurrent runs.

## 21: What is an output validator?

An output validator is a function you attach with `@agent.output_validator`. It receives the parsed output and can reject it. If it raises `ModelRetry`, the model gets a message and tries again.

```python
from pydantic_ai import Agent, ModelRetry, RunContext

agent = Agent('openai:gpt-4o')

@agent.output_validator
def check_length(ctx: RunContext[None], output: str) -> str:
    if len(output) > 500:
        raise ModelRetry('Answer in under 500 characters.')
    return output
```

## 22: Which model providers does Pydantic AI support?

It supports many providers, including OpenAI, Anthropic, Google (Gemini and Vertex), Groq, Mistral, Cohere, Bedrock, and OpenAI-compatible endpoints such as Ollama or a local server. The exact list changes over time, so check the models page in the docs for the current set.

## 23: What is Logfire in the Pydantic AI ecosystem?

Logfire is the observability platform from the Pydantic team. Pydantic AI integrates with it through OpenTelemetry, so you can see each agent run, model call, and tool call as a trace. You turn it on with `logfire.configure()` and `logfire.instrument_pydantic_ai()`.

## 24: Do you need Logfire to use Pydantic AI?

No. Logfire is optional. Pydantic AI runs without it, and you can export the same OpenTelemetry data to another backend if you prefer.

## 25: How does a tool call get into the model's answer?

The model returns a tool call with the tool name and JSON arguments. Pydantic AI validates the arguments against the function signature, runs the Python function, and sends the return value back to the model as a tool result. The loop repeats until the model returns a final output.

## 26: What does the Agent constructor accept besides the model?

The constructor accepts `output_type`, `instructions`, `system_prompt`, `deps_type`, `tools`, `toolsets`, `model_settings`, `retries`, and `name`, among others. Passing `tools=[...]` is an alternative to the decorators when the functions live in other modules.

## 27: What is a tool that returns a non-string value sent back as?

The return value is serialized to JSON before it is sent to the model. Pydantic models, dataclasses, lists, and dictionaries are all supported. Keep return values small and focused, because every returned token counts toward the context window.

## 28: How do you pass an image or file to a model?

Put it in the user prompt as a list. Text parts are plain strings, and media parts come from `pydantic_ai` classes such as `ImageUrl` or `BinaryContent`.

```python
from pydantic_ai import Agent, ImageUrl

agent = Agent('openai:gpt-4o')
result = agent.run_sync([
    'What is in this picture?',
    ImageUrl(url='https://example.com/cat.jpg'),
])
print(result.output)
```

## 29: What does a run return when you use run_sync?

It returns an `AgentRunResult`. The object holds `output`, the usage, the message history, and metadata about the run. You do not need to wait on a separate object.

## 30: How do you give a tool a different name or description?

Pass `name=` or `description=` to the decorator. This is useful when the function name is not clear to the model.

```python
@agent.tool_plain(name='search_orders', description='Search past orders by customer email.')
def find_orders(email: str) -> list[str]:
    return []
```

## 31: What does the retries argument control?

`retries` sets how many times the agent may retry a tool call or output validation after a `ModelRetry`. You can set a default on the agent and a different value on a single tool.

## 32: Can an agent call another agent?

Yes. You can call one agent from inside a tool of another agent and return its output. Pass the same dependencies or a narrower object if the inner agent needs them.

## 33: What is a common mistake with deps?

Passing a shared mutable object and expecting the model to see changes made by tools. Deps are plain Python objects, so tools can change them, but you should keep them simple and clear about who writes what. Another common mistake is forgetting `deps=` on a run when the agent declares `deps_type`.

## 34: How do you check which model an agent uses?

Read `agent.model`. It returns the model object that the agent resolved from the string or instance you passed.

## 35: What does result.all_messages() contain?

It holds the full list of messages for the run: system and instruction parts, user prompts, model responses, tool calls, and tool returns. You can save it, send it to a database, or pass it to the next run.

## 36: What is the role of the message history type?

Messages are typed objects from `pydantic_ai.messages`, such as `ModelRequest` and `ModelResponse`. Each part within them, such as `TextPart` or `ToolCallPart`, has its own type. You can inspect them to debug a run.

## 37: How do you print tool calls made during a run?

Walk through `result.all_messages()` and check each part's type, or use Logfire to see the trace. Checking the messages is the quickest way to debug without extra tools.

```python
from pydantic_ai.messages import ToolCallPart

for message in result.all_messages():
    for part in message.parts:
        if isinstance(part, ToolCallPart):
            print(part.tool_name, part.args)
```

## 38: What is the difference between a plain tool and a toolset?

A plain tool is a single function. A toolset is a group of tools that share setup, such as an MCP server or a class that bundles related functions. You pass toolsets to the agent with `toolsets=[...]`.

## 39: What does FunctionModel do?

`FunctionModel` lets you write the model as a plain Python function. It is useful for tests because you control exactly what the model returns. It is covered in more depth later, but it is a simple way to fake a model.

## 40: What is TestModel?

`TestModel` is a fake model that generates answers for your output and tool schemas without calling a real provider. It is used in unit tests to check that your agent code runs, without spending money or depending on the network.

## 41: How do you stop tests from calling a real model by accident?

Set `models.ALLOW_MODEL_REQUESTS = False` in your test setup. Any attempt to call a real provider then raises an error. You can also override the agent with a test model for specific tests.

## 42: What is a run in Pydantic AI?

A run is one call to `run`, `run_sync`, or `run_stream`. It covers the loop of model requests and tool calls until the agent returns a final output. Each run has its own usage count and message list.

## 43: What is the typed API for agents?

Agents are generic over the dependency type and the output type, so editors and type checkers know the shape of `result.output`. Running a type checker such as mypy or pyright on your agent code catches many wiring mistakes early.

## 44: Why do people like Pydantic AI for FastAPI apps?

It uses Pydantic models for both input and output, so the same models can describe your API schema and your agent output. An agent call inside a FastAPI route returns a validated object you can send back to the client directly.

## 45: What does the name pydantic-graph refer to?

It is a separate package in the same project for building graph-based workflows with typed state. It is not required for a simple agent. You reach for it when you need explicit steps, branches, or loops with saved state.

## 46: What does the agent do when the model returns text instead of calling the output tool?

With plain text output (`str`), the text is the output and the run ends. With a structured output type, the framework expects the model to fill the output shape. If the answer does not match, it sends a retry message to the model.

## 47: What is the default Python version requirement?

Recent 2.x releases require a modern Python 3 version, currently 3.10 or newer. Check the project metadata for the exact minimum before you deploy.

## 48: How do you run an agent from a script with a timeout?

Use `asyncio.wait_for` around `agent.run`. This is a plain Python approach, and it works with any async call. When the timeout hits, the run is cancelled and `asyncio.TimeoutError` is raised.

```python
import asyncio

async def ask(question: str) -> str:
    result = await asyncio.wait_for(agent.run(question), timeout=30)
    return result.output
```

## 49: What is the difference between a tool error and a model error?

A tool error happens inside your Python function. If it is a bad input, raise `ModelRetry` so the model can fix it. If it is an outage or a bug, let the exception propagate, because the model cannot fix a broken server. Model errors come from the provider and are usually retried by the provider SDK or raised to you.

## 50: What is one good first project to build with Pydantic AI?

A small CLI or web endpoint that takes a question, calls one tool such as a database lookup, and returns a Pydantic model as the answer. It covers agents, tools, deps, structured output, and tests in one place.

# Moderate Questions (51-100)

## 51: How do you build a system prompt from deps at run time?

Use `@agent.system_prompt` on a function that takes `RunContext`. The function runs at the start of each run, so it can read the current user, the date, or a feature flag from `ctx.deps`.

```python
from dataclasses import dataclass
from pydantic_ai import Agent, RunContext

@dataclass
class Deps:
    locale: str

agent = Agent('openai:gpt-4o', deps_type=Deps)

@agent.system_prompt
def prompt_for_locale(ctx: RunContext[Deps]) -> str:
    return f'Reply in the {ctx.deps.locale} language.'
```

## 52: What is the difference between system_prompt and instructions when you pass a dynamic function?

Both accept a function that receives `RunContext`. System prompt functions are stored as message parts, so they stay in the history you pass forward. Instruction functions are evaluated again on every run and are not kept in old history. Use instructions for guidance that should always reflect the current state, such as today's date.

## 53: How do you control the number of retries for a single tool?

Set `retries=` on the decorator. The value overrides the agent-level default for that tool only.

```python
@agent.tool(retries=3)
async def fetch_price(ctx: RunContext[Deps], sku: str) -> float:
    """Return the current price for a product SKU."""
    return await ctx.deps.catalog.price(sku)
```

## 54: How does the tool's ctx.retry counter help?

`ctx.retry` tells you how many times this tool has already been retried in the run. You can use it to change behavior on later attempts, for example to fall back to a cheaper search after the first failure.

## 55: What is output_type when you want the model to return either text or a structured result?

Pass a list or union, such as `output_type=[str, Invoice]`. The model can answer with plain text or with an `Invoice`. The output is typed as the union, so you check with `isinstance` before using it.

```python
from pydantic import BaseModel
from pydantic_ai import Agent

class Invoice(BaseModel):
    number: str
    total: float

agent = Agent('openai:gpt-4o', output_type=[str, Invoice])
result = agent.run_sync('Is there an invoice in this email? ...')
if isinstance(result.output, Invoice):
    print(result.output.total)
else:
    print(result.output)
```

## 56: What are ToolOutput, NativeOutput, and PromptedOutput?

These are markers you wrap around an output type to choose how the model produces it. `ToolOutput` makes the output an output tool call. `NativeOutput` uses the provider's built-in structured output mode when it exists. `PromptedOutput` puts the schema in the prompt and parses the text, which works with models that have no structured output support.

## 57: Why would you pick ToolOutput over the default?

The default mode depends on the model's capabilities. Choosing `ToolOutput` makes the behavior explicit, and it lets you set options such as a custom tool name or description. Use it when a provider handles the default mode poorly or when you need a stable tool name.

## 58: How do you validate an output with access to deps?

Use `@agent.output_validator` with a function that takes `RunContext` and the output. You can check the output against deps, for example to confirm that an ID in the answer exists in the database.

```python
from pydantic_ai import ModelRetry, RunContext

@agent.output_validator
async def check_order_exists(ctx: RunContext[Deps], output: Invoice) -> Invoice:
    if not await ctx.deps.orders.exists(output.number):
        raise ModelRetry(f'Order {output.number} does not exist. Check the number.')
    return output
```

## 59: What is a toolset?

A toolset is an object that provides a set of tools to the agent. Built-in examples include a function toolset that groups plain functions, a combined toolset that merges several toolsets, and MCP server toolsets. You pass them with `toolsets=[...]`, and the agent sees every tool from each one.

## 60: How do you group functions into a reusable toolset?

Create a `FunctionToolset`, decorate functions with its `@toolset.tool` decorator, and pass the toolset to the agent. This is cleaner than many decorators on one agent when the tools belong to one feature.

```python
from pydantic_ai import Agent, RunContext
from pydantic_ai.toolsets import FunctionToolset

billing = FunctionToolset()

@billing.tool
def list_invoices(ctx: RunContext[Deps], customer_id: str) -> list[str]:
    """List invoice numbers for a customer."""
    return []

agent = Agent('openai:gpt-4o', deps_type=Deps, toolsets=[billing])
```

## 61: How do you avoid tool name clashes when you combine toolsets?

Use a prefixed toolset, which adds a prefix to every tool name in it. Names then stay unique across two MCP servers or two groups of functions that both have a `search` tool.

## 62: What does a filtered toolset let you do?

It wraps another toolset and hides some tools based on a function you provide. This is useful to show different tools to different users or to limit the tools for a run based on deps.

## 63: How do you require human approval before a tool runs?

Set `requires_approval=True` on the tool, and let the output type include `DeferredToolRequests`. When the model calls that tool, the run stops and returns the pending calls. Your app asks a person, then resumes the run with the decisions.

```python
from pydantic_ai import Agent, DeferredToolRequests

agent = Agent(
    'openai:gpt-4o',
    output_type=[str, DeferredToolRequests],
)

@agent.tool_plain(requires_approval=True)
def delete_account(user_id: str) -> str:
    """Delete a user account. Needs human approval."""
    return f'Deleted {user_id}'
```

## 64: What does the MCP support look like?

Pydantic AI can use Model Context Protocol servers as toolsets. The classes live in `pydantic_ai.mcp`, for example `MCPServerStdio` for a local process and `MCPServerStreamableHTTP` for a remote server. You pass the server in `toolsets=[...]`, and the agent sees its tools.

## 65: How do you start a local MCP server from an agent?

Create `MCPServerStdio` with the command and arguments. The framework starts the process when the agent run needs it and stops it when the run ends or the agent context closes.

```python
from pydantic_ai import Agent
from pydantic_ai.mcp import MCPServerStdio

server = MCPServerStdio('uv', args=['run', 'mcp-server-time'])
agent = Agent('openai:gpt-4o', toolsets=[server])

async def main():
    async with agent:
        result = await agent.run('What time is it in Tokyo?')
        print(result.output)
```

## 66: Why use async with agent in the MCP example?

The `async with agent` block opens the MCP connections and closes them at the end. Without it, the server may start and stop for each run, which costs time. Keeping the block open across several runs reuses one connection.

## 67: What is the difference between run_stream and run_stream_events?

`run_stream` gives you the final output as it forms, mostly for text or partial structured output. `run_stream_events` gives a stream of events for the whole run, including model request parts, tool calls, and tool results. Use events when you want to show progress in a UI.

## 68: What is agent.iter used for?

`agent.iter` lets you step through the run node by node. You get each model request and each tool call as a separate step, and you can inspect or change state between steps. It is useful for custom loops, logging, or stopping a run based on your own rules.

```python
async with agent.iter('Plan a trip to Lisbon') as run:
    async for node in run:
        print(type(node).__name__)
print(run.result.output)
```

## 69: What is an event stream handler?

It is a function you pass to the run with `event_stream_handler=`. The framework calls it with the stream of events from the run, so you can log or display progress without changing the agent code.

## 70: How do you test an agent without calling a real model?

Use `TestModel`. Pass it as the model with `agent.override(model=TestModel())` or the `model=` argument in a test. It produces valid output for your schemas, so tests check the wiring and not the model's wording.

```python
from pydantic_ai.models.test import TestModel

def test_invoice_flow():
    with agent.override(model=TestModel()):
        result = agent.run_sync('Find invoice 42')
    assert result.output is not None
```

## 71: What does TestModel call_tools do?

By default `TestModel` calls every tool that the agent has, so you can check that tools run without writing a fake model response for each call. You can restrict this with `call_tools=[...]` to test one tool at a time.

## 72: How do you control the exact text TestModel returns?

Set `custom_output_text` on the `TestModel`. The model then returns that string as its text output. For structured output, `TestModel` generates data that matches the schema.

## 73: When do you write a FunctionModel instead of TestModel?

Use `FunctionModel` when you need a specific sequence of responses, for example a tool call followed by a final answer. You write a function that receives the messages and returns a `ModelResponse`. The test then checks exactly what the agent does with each reply.

## 74: What is agent.override useful for in tests?

It swaps the model, deps, or toolsets for the duration of a `with` block. The production code stays the same, and the test runs with a fake model or fake dependencies. It works well with pytest fixtures.

## 75: What is capture_run_messages?

It is a context manager from `pydantic_ai` that records the messages from runs inside the block. You use it in tests to check what the model saw and returned, without changing the code under test.

## 76: How do you turn on Logfire tracing for an agent?

Install the Logfire SDK, call `logfire.configure()` once at startup, and call `logfire.instrument_pydantic_ai()`. Each agent run, model request, and tool call then shows up as a span. Logfire reads the token and API key from its own environment variables or config.

```python
import logfire

logfire.configure()
logfire.instrument_pydantic_ai()
```

## 77: What do you see in a Logfire trace for an agent run?

You see the agent run as a parent span, with child spans for each model request and each tool call. Each span shows its inputs, outputs, token usage, and duration. This makes it easy to find which step was slow or which tool returned a bad value.

## 78: How do you handle a provider error such as a rate limit?

Catch `ModelHTTPError` from `pydantic_ai.exceptions` for HTTP status errors from the provider. Use the status code to decide whether to back off and retry. Retry logic can also live in the provider client, where you set the HTTP client options.

## 79: What does UnexpectedModelBehavior mean?

It is raised when the model returns something the framework cannot use, for example a malformed tool call that keeps failing after the allowed retries. It signals that the model did not follow the contract. Log the messages with `capture_run_messages` or Logfire, then tighten the prompt, the output type, or the retry limit.

## 80: How do you fall back to a second model when the first one fails?

Use `FallbackModel` with the models in order. If the first model raises an error, the framework tries the next one. It is a good way to handle provider outages without changing the agent code.

```python
from pydantic_ai import Agent
from pydantic_ai.models.fallback import FallbackModel

model = FallbackModel('openai:gpt-4o', 'anthropic:claude-sonnet-4-5')
agent = Agent(model)
```

## 81: How do you set the API key and base URL for a provider?

Set the standard environment variable for the provider, such as `OPENAI_API_KEY`, or pass a provider object with the key and base URL. The provider object is useful when you talk to an OpenAI-compatible server or when you have more than one account.

```python
from pydantic_ai import Agent
from pydantic_ai.models.openai import OpenAIChatModel
from pydantic_ai.providers.openai import OpenAIProvider

model = OpenAIChatModel(
    'llama3.1',
    provider=OpenAIProvider(base_url='http://localhost:11434/v1', api_key='not-needed'),
)
agent = Agent(model)
```

## 82: How do you save message history between requests in a web app?

Serialize `result.all_messages()` to JSON and store it, for example in Postgres or Redis, keyed by the conversation ID. On the next request, load the JSON and pass it as `message_history`. The framework ships a type adapter for messages to make this round trip safe.

```python
from pydantic_ai.messages import ModelMessagesTypeAdapter

raw = ModelMessagesTypeAdapter.dump_json(result.all_messages())
history = ModelMessagesTypeAdapter.validate_json(raw)
```

## 83: What does a history processor do?

A history processor is a function that edits the message list before each model request. Use it to trim old messages, drop tool output you no longer need, or summarize the start of a long chat. You pass it with `history_processors=[...]` on the agent.

## 84: How do you stream a partial structured output?

Use `run_stream` and call `stream_output()` on the result. You get a series of partial objects as the JSON fills in, so a UI can show fields before the whole answer is done. The final object is still validated when the stream ends.

## 85: What is the difference between stream_text and stream_output?

`stream_text` yields the text as it arrives and works for plain string outputs. `stream_output` yields the output object, which is useful when `output_type` is a model. Pick the one that matches your output type.

## 86: How does a tool access the usage of the run so far?

The tool receives `RunContext`, and `ctx.usage` holds the usage counters for the current run. You can use this to stop expensive tools when the budget is low, or to log what has been spent.

## 87: What is a delegation pattern with two agents?

A parent agent has a tool that calls a child agent. The child agent has its own instructions and output type. The parent gets back a clean result, and the child's internal steps do not clutter the parent's history.

```python
research_agent = Agent('openai:gpt-4o', output_type=list[str])

@parent_agent.tool
async def research(ctx: RunContext[Deps], topic: str) -> list[str]:
    """Find key facts about a topic."""
    result = await research_agent.run(topic, usage=ctx.usage)
    return result.output
```

## 88: Why pass usage=ctx.usage when you delegate?

Passing the parent's usage object into the child run keeps one shared count, so `UsageLimits` apply to the whole tree of calls. Without it, the child run starts from zero and the limit does not see the child's spend.

## 89: How do you test a tool that reads from deps?

Build a small fake deps object, for example a dataclass with an in-memory dictionary instead of a database. Pass it with `deps=` in the test. The tool code stays the same, and the test does not touch the network.

## 90: What is pydantic-evals used for?

It is a companion package for evaluating agents. You define a `Dataset` of `Case` objects with inputs and expected outputs, run the agent over them, and score the results with evaluators. It gives you a repeatable check before you change a prompt or swap a model.

## 91: What is an evaluator in pydantic-evals?

An evaluator is a function or class that scores one case. It can check exact values, compare to an expected output, or ask a model to judge the answer. You attach evaluators to the dataset, and the report shows the scores per case.

## 92: Why run evals when you already have unit tests?

Unit tests with `TestModel` check your code paths. Evals use a real model and check answer quality, which unit tests cannot measure. Run evals when you change prompts, tools, or models, and keep unit tests for fast checks in CI.

## 93: How do you pass a timeout or model setting to only one run?

Pass `model_settings` on the run call. Settings such as `timeout` can be set there too, depending on the provider. The per-run value wins over the agent-level default.

## 94: How do you limit the total number of tool calls in a run?

Use `UsageLimits(tool_calls_limit=...)`. When the limit is reached, the run raises `UsageLimitExceeded`, so you can stop a model that keeps calling tools in a loop.

## 95: What is the cost of a run with many tool calls?

Each model request sends the full history again, so input tokens grow with every step. A long tool loop costs much more than a single call with the same answer. Keep tool outputs short and set limits to control the bill.

## 96: How do you add a custom HTTP client for a provider?

Pass an `httpx.AsyncClient` to the provider object, for example `OpenAIProvider(http_client=...)`. This lets you set proxies, timeouts, retries at the transport level, or custom headers. It is the right place to configure network behavior, not the agent.

## 97: How do you use Pydantic AI with a web framework such as Django?

Call `agent.run_sync` in a synchronous view or `await agent.run` in an async view. Keep the agent at module level, pass per-request data through `deps`, and store conversation state in your database through `message_history`.

## 98: What is an agent name used for?

The `name` argument labels the agent in traces and logs. It is helpful when you run several agents and want Logfire spans to show which agent ran.

## 99: What does the output of run_sync look like when a tool is deferred?

The run returns the `DeferredToolRequests` object as the output. It lists the tool calls that wait for approval. You check the type of `result.output`, ask the user, then start a new run with the decisions as `DeferredToolResults`.

## 100: What is a good way to organize agent code in a real project?

Keep one module per agent with its `Agent` object, its output types, and its tools. Put deps classes and provider setup in a shared module. Keep prompts in files or constants so they are easy to review. Test each agent with `TestModel` and run evals for quality checks.

# Advanced Questions (101-150)

## 101: How does an agent run work internally?

The agent builds a graph of nodes. A user prompt node sends the request to the model. A model request node parses the response. If the response has tool calls, a call-tools node runs them and returns to the model request node. The loop ends with an end node that carries the final output. `agent.iter` exposes these nodes one at a time.

## 102: How does Pydantic AI turn a Python function into a tool schema?

It inspects the function signature with type hints and builds a JSON schema from them through Pydantic. Parameter descriptions come from the docstring when it is in a recognized format. At call time, the model's JSON arguments go through the same validation, so a bad value triggers a `ModelRetry` path instead of a Python crash.

## 103: What does strict mode mean for tool schemas?

Strict mode asks the provider to enforce the JSON schema exactly, which reduces malformed arguments. Not every provider or schema supports it, because some JSON schema features are rejected. Test your schemas against the provider you use before you turn strict mode on everywhere.

## 104: How does the agent handle parallel tool calls?

A model may return several tool calls in one response. The framework runs them concurrently when they are async, and each result goes back to the model in the same order as the calls. If you need strict ordering or shared state, make the tools safe for concurrent use, for example with locks around shared resources.

## 105: What makes a tool safe to run in a retry loop?

Idempotency. If the tool writes to a database or sends an email, a retry can repeat the side effect. Use idempotency keys, check for an existing record first, or move the write to a separate step with a clear commit point.

## 106: What is durable execution in Pydantic AI?

Durable execution means a long agent run can survive crashes, restarts, and long waits. The framework saves each step, such as model calls and tool calls, in a durable backend and resumes from the last saved step. Pydantic AI has integrations with workflow engines such as Temporal, DBOS, and Prefect for this.

## 107: What rule must durable workflow code follow?

Workflow code must be deterministic when it replays. Random values, the current time, and network calls should go through the framework's wrapped steps or the engine's activity API. Otherwise a replay can take a different path and break the saved history.

## 108: How do durable tools differ from normal tools in a durable agent?

A durable tool runs as an activity or step in the workflow engine. Its result is stored, so a replay does not run the side effect again. This is the reason to choose a durable step for payments or emails. Normal tools may run again after a crash.

## 109: What is pydantic-graph and how does it differ from an agent?

pydantic-graph is a library for typed state machines. You define nodes as classes that inherit from `BaseNode`, each with a `run` method that returns the next node or `End`. An agent is one kind of loop with a fixed model-and-tool shape, while a graph lets you design the steps yourself.

## 110: How do you define shared state in a pydantic-graph workflow?

Create a state object, usually a dataclass, and pass it to the `Graph` when you build it. Each node receives a `GraphRunContext` that gives access to the state and deps. Nodes update the state as the workflow moves forward.

## 111: How does pydantic-graph persist workflow progress?

You can attach a state persistence object to the graph run. After each node, the persistence layer saves the current node and state. A later process can load the snapshot and continue from that node. The file-based option is useful for local development, and a database-backed option suits production.

## 112: How do you draw a pydantic-graph workflow?

pydantic-graph can produce a Mermaid diagram from the graph definition. You paste the output into a Markdown viewer or docs site to see the nodes and edges. The diagram is generated from code, so it stays in sync with the actual transitions.

## 113: How does pydantic-evals handle nondeterministic model output?

Evals rarely expect an exact string. Evaluators score properties such as containing a key fact, valid JSON, or a passing grade from an LLM judge. You track the pass rate across runs and set a threshold, rather than failing on one unlucky answer.

## 114: What is an LLM judge evaluator and what are its risks?

An LLM judge is an evaluator that asks a model to grade an answer against a rubric. It scales better than human review, but it has bias, drift when the judge model changes, and cost. Calibrate it against a small set of human labels and pin the judge model version.

## 115: How do you keep evals from becoming flaky in CI?

Use a fixed model version, low temperature, a set of cases with clear pass rules, and thresholds on aggregate scores rather than single cases. Store past results so you can compare runs. Run the full eval suite on a schedule or on prompt changes, not on every commit if cost is high.

## 116: How do you test a custom model class?

Implement the model interface in a class and write tests that feed it fixed requests and check the responses it builds. Use record and replay for the real provider calls so CI does not depend on the network. Keep the fake model close to the real one so tests catch protocol mistakes.

## 117: How does a custom model differ from FunctionModel?

`FunctionModel` is a function you write for tests or simple logic, and it receives the message list and returns a response. A custom model class implements the full model interface, including request settings, streaming, and profile details. You write one when you integrate a provider the framework does not support.

## 118: What are model profiles?

A model profile describes what a model supports, such as tool calling, structured output modes, and JSON schema features. The framework uses it to pick the right output mode and to adjust the schema for the provider. When you add a new model name, check its profile so the default behavior matches the model's capabilities.

## 119: How would you handle a prompt injection attack that reaches a tool?

Treat tool results and fetched pages as untrusted data. Limit each tool to the minimum permission it needs, require approval for write or delete actions, and validate arguments in Python before using them. Do not let the model choose the user ID or account; take that value from deps set by your auth layer.

## 120: Why should deps hold authentication data and not the prompt?

Prompts are text the model can be talked out of. Deps are Python objects that your code sets after authentication. A tool that reads the user ID from deps cannot be tricked by a message that says it belongs to another user.

## 121: How do you scale agents to many concurrent requests?

Use async runs so one process handles many requests while it waits on the provider. Set limits on concurrency per provider key to respect rate limits. Use a queue or durable workflow for long jobs, and keep the agent object shared and stateless.

## 122: How do you handle provider rate limits in a high-volume app?

Catch the rate limit error, back off with jitter, and retry within a budget. Spread load across keys or regions if the provider allows it. Track token use per request with usage counters so you can estimate spend before a limit is hit.

## 123: What does an OpenTelemetry span for a model call usually record?

It records the model name, the provider, the input and output token counts, the finish reason, and timing. Pydantic AI follows the OpenTelemetry generative AI conventions where they exist. You can export these spans to any OpenTelemetry backend, not just Logfire.

## 124: Why would you disable message content in traces?

Prompts and responses can contain personal data or secrets. Traces with full content help debugging but may break privacy rules. Turn content capture off in production or redact it before export, and keep metadata such as token counts and latency.

## 125: What is the cost of a large context in a long conversation?

Every model request resends the history, so input tokens grow with each turn. Costs and latency rise, and the model may lose focus on old details. Trim the history with a history processor, summarize older turns, or store facts in deps and a database instead of the chat log.

## 126: How would you design a multi-agent system with a supervisor?

A supervisor agent receives the user request and decides which specialist agent to call. Each specialist is an `Agent` exposed to the supervisor as a tool, with its own tools, instructions, and output type. Keep the number of specialists small, pass only the data each one needs, and log every hand-off so you can debug routing mistakes.

## 127: What are the trade-offs between one agent with many tools and many agents?

One agent with many tools is simpler to build and test, but the tool list and prompt grow, and the model may pick the wrong tool. Many agents keep each prompt focused and make costs easier to split, but they add latency, more model calls, and more failure points. Start with one agent, then split when a single prompt becomes hard to reason about.

## 128: How do you limit the blast radius of an agent that calls write tools?

Use a separate toolset for write actions and only attach it when the user has the right permission. Require approval for destructive calls, set `UsageLimits` to cap the number of writes, and log every call with the user ID from deps. Run the write tools under a database role with minimal rights.

## 129: How do you structure a custom loop with agent.iter for human-in-the-loop checks?

Iterate over the nodes, and stop the loop when a node matches a rule that needs a person. Store the run state, ask the user, and resume later. This gives you full control, but you must handle timeouts, lost connections, and duplicate approvals yourself.

## 130: What happens to pending approvals if the server restarts?

With plain in-memory state, they are lost. Store the deferred tool requests in a database with an ID, and load them when the user returns. Durable execution or a graph with persistence can keep the paused run alive across restarts.

## 131: How does Pydantic AI decide between output modes when a model supports several?

The framework checks the model profile and the output type. It picks the best mode the model supports, such as the native structured output mode, then falls back to tool output or prompted output. If you set the output mode explicitly with a marker, your choice wins and the framework follows it.

## 132: What are the failure modes of prompted output?

The model may add text around the JSON, use the wrong keys, or stop early. Parsing and validation catch these cases, and the framework sends a retry message. High retry counts raise cost, so set limits and monitor how often retries happen in traces.

## 133: How do you write an output validator that calls another model?

Keep the second call async, pass only the needed text, and return the original output when the check passes. Raise `ModelRetry` with a specific reason when it fails. Watch the cost, because each retry repeats the first agent run as well.

## 134: What is the risk of a validator that makes a slow network call?

The whole run waits on that call, and a slow validator can time out the request. Add a timeout, cache repeated checks, and keep the validator idempotent, since it may run more than once in a retry.

## 135: How do you stream results to a browser with server-sent events?

Run the agent with `run_stream_events` or `run_stream` in an async endpoint. Wrap each event in an SSE frame and write it to the response as it arrives. Send a final event with the validated output so the client does not have to parse partial text.

## 136: How do you handle cancellation of a streaming run?

Close the stream when the client disconnects. In async code, cancel the task that runs the agent, which stops the provider request. Make sure tools with side effects either finish or roll back, because a cancel can happen between two tool calls.

## 137: What is a safe way to version prompts?

Keep prompts in files with a version field, load them by version, and record the version in each trace. This lets you compare outputs across prompt changes with evals and roll back fast. Avoid editing a prompt in place without a new version tag.

## 138: How do evals measure a change in model version?

Run the same dataset on the old and new model, then compare scores per evaluator. Look at cost and latency too, since a better model can be slower. Check the individual failures, because an average can hide a new kind of mistake.

## 139: What are experiments in pydantic-evals used for?

An experiment is one run of a dataset with a specific agent setup, such as a model, prompt version, or set of tools. Comparing experiments shows which setup wins on the cases you care about. Keep experiment names clear so the report is easy to read later.

## 140: How do you keep private test data out of eval reports?

Store the dataset outside the repo or in a secret store, redact personal fields before logging, and turn off content capture in traces. Share reports only with people who have access to the data, and delete old runs on a schedule.

## 141: Why is TestModel not enough for a streaming feature?

TestModel returns simple outputs, so it does not reproduce the timing of real streamed chunks, partial objects, or dropped connections. For streaming, write a `FunctionModel` that emits the chunks you want to simulate, or use recorded real responses.

## 142: How do you test that a durable workflow resumes after a crash?

Start a run, stop the worker at a known step, restart it, and check that the run finishes without repeating side effects. Use a test backend that matches production for the workflow engine. Count the calls to each side-effect tool in the test to prove idempotency.

## 143: What is the main risk of retrying a failed model request?

The retry may cost more tokens, change the answer, or repeat a tool call that already ran. Retries inside the run are safe for read tools but risky for write tools. Make write tools idempotent before you allow the agent to retry them.

## 144: How do you decide when to use pydantic-graph instead of a plain agent?

Use a graph when the process has known steps with branches, loops, or saved state that must survive restarts, such as an approval flow or a multi-stage document pipeline. A plain agent fits when the model decides the next step with tools. A graph also makes the flow easier to test node by node.

## 145: How do you migrate an app from an older Pydantic AI release to a newer one?

Read the upgrade guide for each version between the two, then update one API at a time. Typical changes include renamed result fields, moved imports, and removed deprecated methods. Run the test suite and evals after each step, and pin the version in your lock file.

## 146: What is the importance of a stable output schema for downstream services?

Other services depend on the exact fields and types, so a change in the Pydantic model can break them. Version the output model, add new fields as optional, and test the JSON schema in CI. This keeps the agent a safe producer of data for the rest of the system.

## 147: How do you handle very long tool outputs?

Truncate or summarize them in the tool before returning, return a reference ID and fetch details on demand, or store the full result in deps for later lookup. Long outputs cost tokens on every later request, so keep the value the model needs and nothing more.

## 148: Why is the Agent object often defined at module level, and when is that a problem?

Module-level agents are created once and reused, which is efficient and easy to test with overrides. The problem appears when the agent needs settings that differ per tenant or per request. In that case build the agent with a factory function, or pass per-tenant values through deps and the system prompt functions.

## 149: How would you design the observability for an agent in production?

Turn on tracing with Logfire or OpenTelemetry, tag spans with the user, tenant, agent name, and prompt version, and export token usage and latency metrics. Set alerts on error rates, retry counts, and cost per request. Keep content capture off or redacted, and review traces weekly to find prompts that need work.

## 150: What trade-offs do you consider when choosing Pydantic AI for a new project?

Pydantic AI gives typed outputs, a model-agnostic API, testable tools with deps, and integrations with observability and durable engines. It is younger than some alternatives, so check the APIs you rely on against the current docs and pin versions. Compare it with other frameworks on the features you need, such as graph workflows, MCP support, and the workflow engine you already run.
