# Smolagents Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target smolagents v1.26.0, the Hugging Face library for agents that write their actions as Python code. Code examples are in Python, since smolagents is a Python library.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is smolagents?](#1-what-is-smolagents)
- [2: How do you install smolagents?](#2-how-do-you-install-smolagents)
- [3: What is the smallest working smolagents program?](#3-what-is-the-smallest-working-smolagents-program)
- [4: What are the two agent classes in smolagents?](#4-what-are-the-two-agent-classes-in-smolagents)
- [5: Which agent class is the default?](#5-which-agent-class-is-the-default)
- [6: What does the ReAct loop mean in smolagents?](#6-what-does-the-react-loop-mean-in-smolagents)
- [7: What is a tool in smolagents?](#7-what-is-a-tool-in-smolagents)
- [8: How do you define a tool with the decorator?](#8-how-do-you-define-a-tool-with-the-decorator)
- [9: How do you write a tool as a class?](#9-how-do-you-write-a-tool-as-a-class)
- [10: What is the inputs dictionary in a Tool class?](#10-what-is-the-inputs-dictionary-in-a-tool-class)
- [11: Which model class does smolagents use by default in the examples?](#11-which-model-class-does-smolagents-use-by-default-in-the-examples)
- [12: What other model classes does smolagents provide?](#12-what-other-model-classes-does-smolagents-provide)
- [13: How do you call an agent with a task?](#13-how-do-you-call-an-agent-with-a-task)
- [14: What does the max_steps parameter control?](#14-what-does-the-max_steps-parameter-control)
- [15: What is the final answer step?](#15-what-is-the-final-answer-step)
- [16: What is the verbosity_level parameter used for?](#16-what-is-the-verbosity_level-parameter-used-for)
- [17: What does the reset parameter in agent.run do?](#17-what-does-the-reset-parameter-in-agentrun-do)
- [18: How do you pass extra variables into a run?](#18-how-do-you-pass-extra-variables-into-a-run)
- [19: What is the instructions parameter?](#19-what-is-the-instructions-parameter)
- [20: What are managed agents?](#20-what-are-managed-agents)
- [21: What are the base tools?](#21-what-are-the-base-tools)
- [22: How do you give an agent access to the memory of its past steps?](#22-how-do-you-give-an-agent-access-to-the-memory-of-its-past-steps)
- [23: How do you clear the agent memory manually?](#23-how-do-you-clear-the-agent-memory-manually)
- [24: What does the planning_interval parameter do?](#24-what-does-the-planning_interval-parameter-do)
- [25: What is authorized_imports and why does it matter?](#25-what-is-authorized_imports-and-why-does-it-matter)
- [26: What does the executor_type parameter on CodeAgent do?](#26-what-does-the-executor_type-parameter-on-codeagent-do)
- [27: Is the local executor a security sandbox?](#27-is-the-local-executor-a-security-sandbox)
- [28: What is the difference between a model and an agent?](#28-what-is-the-difference-between-a-model-and-an-agent)
- [29: How do you read the final output of a run with the full result?](#29-how-do-you-read-the-final-output-of-a-run-with-the-full-result)
- [30: What is the Hugging Face token used for in smolagents?](#30-what-is-the-hugging-face-token-used-for-in-smolagents)
- [31: How do you pass a model_id to InferenceClientModel?](#31-how-do-you-pass-a-model_id-to-inferenceclientmodel)
- [32: How do you use a local model with smolagents?](#32-how-do-you-use-a-local-model-with-smolagents)
- [33: How do you use OpenAI-compatible or LiteLLM-backed models?](#33-how-do-you-use-openai-compatible-or-litellm-backed-models)
- [34: What is the Python version requirement for smolagents?](#34-what-is-the-python-version-requirement-for-smolagents)
- [35: What is the Tool base class attribute called output_type?](#35-what-is-the-tool-base-class-attribute-called-output_type)
- [36: What are the required parts of a Tool subclass?](#36-what-are-the-required-parts-of-a-tool-subclass)
- [37: Why does the description of a tool matter so much?](#37-why-does-the-description-of-a-tool-matter-so-much)
- [38: How do you run one agent's code in the console with more detail?](#38-how-do-you-run-one-agents-code-in-the-console-with-more-detail)
- [39: What does agent.replay do?](#39-what-does-agentreplay-do)
- [40: What is the GradioUI class?](#40-what-is-the-gradioui-class)
- [41: How do you write a final answer check?](#41-how-do-you-write-a-final-answer-check)
- [42: What is the default behavior of the agent when a tool call fails?](#42-what-is-the-default-behavior-of-the-agent-when-a-tool-call-fails)
- [43: What are the TaskStep and ActionStep classes?](#43-what-are-the-taskstep-and-actionstep-classes)
- [44: What is FinalAnswerStep?](#44-what-is-finalanswerstep)
- [45: How do you build an agent that calls only a fixed set of tools?](#45-how-do-you-build-an-agent-that-calls-only-a-fixed-set-of-tools)
- [46: What is the code_block_tags parameter for?](#46-what-is-the-code_block_tags-parameter-for)
- [47: What does max_print_outputs_length do?](#47-what-does-max_print_outputs_length-do)
- [48: What is the difference between stream and streaming outputs in smolagents?](#48-what-is-the-difference-between-stream-and-streaming-outputs-in-smolagents)
- [49: How do you save an agent to a folder?](#49-how-do-you-save-an-agent-to-a-folder)
- [50: What is the purpose of the smolagents Hub integration?](#50-what-is-the-purpose-of-the-smolagents-hub-integration)

### Moderate Questions (51-100)

- [51: When would you choose ToolCallingAgent over CodeAgent?](#51-when-would-you-choose-toolcallingagent-over-codeagent)
- [52: What are the trade-offs between CodeAgent and ToolCallingAgent?](#52-what-are-the-trade-offs-between-codeagent-and-toolcallingagent)
- [53: How do you run a CodeAgent with a Docker executor?](#53-how-do-you-run-a-codeagent-with-a-docker-executor)
- [54: How do you run a CodeAgent in an E2B sandbox?](#54-how-do-you-run-a-codeagent-in-an-e2b-sandbox)
- [55: What remote executors does smolagents support?](#55-what-remote-executors-does-smolagents-support)
- [56: Why should you call cleanup on an agent that uses a remote executor?](#56-why-should-you-call-cleanup-on-an-agent-that-uses-a-remote-executor)
- [57: What is the purpose of passing an executor object directly?](#57-what-is-the-purpose-of-passing-an-executor-object-directly)
- [58: How do you control the cost of an agent run?](#58-how-do-you-control-the-cost-of-an-agent-run)
- [59: How do you add a planning step to an agent?](#59-how-do-you-add-a-planning-step-to-an-agent)
- [60: What are step callbacks used for?](#60-what-are-step-callbacks-used-for)
- [61: How do you add a managed agent to a parent agent?](#61-how-do-you-add-a-managed-agent-to-a-parent-agent)
- [62: What does provide_run_summary do for a managed agent?](#62-what-does-provide_run_summary-do-for-a-managed-agent)
- [63: How do you write a custom tool that calls an HTTP API?](#63-how-do-you-write-a-custom-tool-that-calls-an-http-api)
- [64: How do you load a tool that someone shared on the Hub?](#64-how-do-you-load-a-tool-that-someone-shared-on-the-hub)
- [65: How do you turn a LangChain tool into a smolagents tool?](#65-how-do-you-turn-a-langchain-tool-into-a-smolagents-tool)
- [66: How do you use tools from an MCP server?](#66-how-do-you-use-tools-from-an-mcp-server)
- [67: What does the step_callbacks dictionary form let you do?](#67-what-does-the-step_callbacks-dictionary-form-let-you-do)
- [68: How do you stream the steps of a run to your own code?](#68-how-do-you-stream-the-steps-of-a-run-to-your-own-code)
- [69: How do you pass images to an agent?](#69-how-do-you-pass-images-to-an-agent)
- [70: How do you handle errors raised by a tool?](#70-how-do-you-handle-errors-raised-by-a-tool)
- [71: What is a common way to protect against prompt injection from web results?](#71-what-is-a-common-way-to-protect-against-prompt-injection-from-web-results)
- [72: How do you add a check that stops the agent from returning a bad answer?](#72-how-do-you-add-a-check-that-stops-the-agent-from-returning-a-bad-answer)
- [73: How do you customize the prompt templates?](#73-how-do-you-customize-the-prompt-templates)
- [74: What does the executor's authorized import list protect against?](#74-what-does-the-executors-authorized-import-list-protect-against)
- [75: How do you test an agent without spending money on a real model?](#75-how-do-you-test-an-agent-without-spending-money-on-a-real-model)
- [76: How do you read the steps an agent took after a run?](#76-how-do-you-read-the-steps-an-agent-took-after-a-run)
- [77: What is the difference between get_succinct_steps and get_full_steps?](#77-what-is-the-difference-between-get_succinct_steps-and-get_full_steps)
- [78: How do you get all the code the CodeAgent wrote in one run?](#78-how-do-you-get-all-the-code-the-codeagent-wrote-in-one-run)
- [79: How do you inspect how many tokens a run used?](#79-how-do-you-inspect-how-many-tokens-a-run-used)
- [80: What does agent.visualize() show?](#80-what-does-agentvisualize-show)
- [81: How do you turn on tracing or telemetry for smolagents?](#81-how-do-you-turn-on-tracing-or-telemetry-for-smolagents)
- [82: What should telemetry capture, and what should it avoid?](#82-what-should-telemetry-capture-and-what-should-it-avoid)
- [83: How do you save agent logs to a file?](#83-how-do-you-save-agent-logs-to-a-file)
- [84: How do you stop a running agent?](#84-how-do-you-stop-a-running-agent)
- [85: What does max_tool_threads control in ToolCallingAgent?](#85-what-does-max_tool_threads-control-in-toolcallingagent)
- [86: What does use_structured_outputs_internally do on CodeAgent?](#86-what-does-use_structured_outputs_internally-do-on-codeagent)
- [87: How do you save an agent to a folder and load it again?](#87-how-do-you-save-an-agent-to-a-folder-and-load-it-again)
- [88: What is to_dict and from_dict used for?](#88-what-is-to_dict-and-from_dict-used-for)
- [89: How do you push an agent to the Hub as a private repository?](#89-how-do-you-push-an-agent-to-the-hub-as-a-private-repository)
- [90: How do you open a pull request on the Hub instead of pushing directly?](#90-how-do-you-open-a-pull-request-on-the-hub-instead-of-pushing-directly)
- [91: How do you deploy an agent as a Hugging Face Space?](#91-how-do-you-deploy-an-agent-as-a-hugging-face-space)
- [92: Why should you pin the smolagents version for a production agent?](#92-why-should-you-pin-the-smolagents-version-for-a-production-agent)
- [93: How do you handle a model that returns code in the wrong format?](#93-how-do-you-handle-a-model-that-returns-code-in-the-wrong-format)
- [94: How do you run several agents in parallel from one script?](#94-how-do-you-run-several-agents-in-parallel-from-one-script)
- [95: What happens to the memory when you reuse an agent for several tasks?](#95-what-happens-to-the-memory-when-you-reuse-an-agent-for-several-tasks)
- [96: How do you limit the size of the memory for a long-running agent?](#96-how-do-you-limit-the-size-of-the-memory-for-a-long-running-agent)
- [97: How do you pass a pandas DataFrame to an agent?](#97-how-do-you-pass-a-pandas-dataframe-to-an-agent)
- [98: How do you change the model used by a managed agent?](#98-how-do-you-change-the-model-used-by-a-managed-agent)
- [99: How do you debug an agent that keeps calling the same tool with the same input?](#99-how-do-you-debug-an-agent-that-keeps-calling-the-same-tool-with-the-same-input)
- [100: What are good practices for writing a tool that an agent will use?](#100-what-are-good-practices-for-writing-a-tool-that-an-agent-will-use)

### Advanced Questions (101-150)

- [101: How does the CodeAgent step loop work internally?](#101-how-does-the-codeagent-step-loop-work-internally)
- [102: How does smolagents find the code inside a model output?](#102-how-does-smolagents-find-the-code-inside-a-model-output)
- [103: How does the local executor run code without calling exec on the raw text?](#103-how-does-the-local-executor-run-code-without-calling-exec-on-the-raw-text)
- [104: Why is the local executor not a security sandbox, even with an AST interpreter?](#104-why-is-the-local-executor-not-a-security-sandbox-even-with-an-ast-interpreter)
- [105: How would you threat-model an agent that runs generated code?](#105-how-would-you-threat-model-an-agent-that-runs-generated-code)
- [106: How do secrets reach a remote executor, and how should they?](#106-how-do-secrets-reach-a-remote-executor-and-how-should-they)
- [107: What is the state model of a remote executor?](#107-what-is-the-state-model-of-a-remote-executor)
- [108: How do E2B, Docker and Modal compare for running agent code?](#108-how-do-e2b-docker-and-modal-compare-for-running-agent-code)
- [109: How do you restrict network access for a Docker executor?](#109-how-do-you-restrict-network-access-for-a-docker-executor)
- [110: Why do remote executors add latency, and how do you reduce it?](#110-why-do-remote-executors-add-latency-and-how-do-you-reduce-it)
- [111: How does a managed agent hierarchy affect the step budget?](#111-how-does-a-managed-agent-hierarchy-affect-the-step-budget)
- [112: How do you prevent delegation loops between managed agents?](#112-how-do-you-prevent-delegation-loops-between-managed-agents)
- [113: How does the system prompt get built?](#113-how-does-the-system-prompt-get-built)
- [114: How do you estimate the context size of an agent run?](#114-how-do-you-estimate-the-context-size-of-an-agent-run)
- [115: How do you make an agent's output deterministic enough for tests?](#115-how-do-you-make-an-agents-output-deterministic-enough-for-tests)
- [116: How would you evaluate an agent in a production setting?](#116-how-would-you-evaluate-an-agent-in-a-production-setting)
- [117: How do you handle model rate limits during an agent run?](#117-how-do-you-handle-model-rate-limits-during-an-agent-run)
- [118: How would you run smolagents behind an HTTP API?](#118-how-would-you-run-smolagents-behind-an-http-api)
- [119: What happens to agent memory when the same agent object serves many users?](#119-what-happens-to-agent-memory-when-the-same-agent-object-serves-many-users)
- [120: How do you build a custom model class for smolagents?](#120-how-do-you-build-a-custom-model-class-for-smolagents)
- [121: How do you write a custom executor?](#121-how-do-you-write-a-custom-executor)
- [122: What is the trade-off between a single broad agent and many narrow agents?](#122-what-is-the-trade-off-between-a-single-broad-agent-and-many-narrow-agents)
- [123: When would you choose smolagents over LangGraph or the OpenAI Agents SDK?](#123-when-would-you-choose-smolagents-over-langgraph-or-the-openai-agents-sdk)
- [124: What are the main risks of loading a shared agent or tool from the Hub?](#124-what-are-the-main-risks-of-loading-a-shared-agent-or-tool-from-the-hub)
- [125: How would you design a change process for an agent in production?](#125-how-would-you-design-a-change-process-for-an-agent-in-production)
- [126: How do you make an agent resilient to a tool that returns huge output?](#126-how-do-you-make-an-agent-resilient-to-a-tool-that-returns-huge-output)
- [127: How do you design tools so the model uses them correctly?](#127-how-do-you-design-tools-so-the-model-uses-them-correctly)
- [128: How do you test a tool in isolation before giving it to an agent?](#128-how-do-you-test-a-tool-in-isolation-before-giving-it-to-an-agent)
- [129: What is the purpose of the Tool name attribute when several tools exist?](#129-what-is-the-purpose-of-the-tool-name-attribute-when-several-tools-exist)
- [130: What does the agent do if a model writes code that imports a blocked module?](#130-what-does-the-agent-do-if-a-model-writes-code-that-imports-a-blocked-module)
- [131: How do you handle a run that hits max_steps without an answer?](#131-how-do-you-handle-a-run-that-hits-max_steps-without-an-answer)
- [132: How would you add a human approval step before a risky tool runs?](#132-how-would-you-add-a-human-approval-step-before-a-risky-tool-runs)
- [133: How do you keep an agent's state across process restarts?](#133-how-do-you-keep-an-agents-state-across-process-restarts)
- [134: How do you choose between a smaller and a larger model for an agent?](#134-how-do-you-choose-between-a-smaller-and-a-larger-model-for-an-agent)
- [135: What does a code-writing agent get wrong most often?](#135-what-does-a-code-writing-agent-get-wrong-most-often)
- [136: How do you stop a CodeAgent from running an infinite loop in its code?](#136-how-do-you-stop-a-codeagent-from-running-an-infinite-loop-in-its-code)
- [137: What is the difference between a managed agent and a tool that calls another LLM?](#137-what-is-the-difference-between-a-managed-agent-and-a-tool-that-calls-another-llm)
- [138: How does the choice of model class affect telemetry and debugging?](#138-how-does-the-choice-of-model-class-affect-telemetry-and-debugging)
- [139: How would you migrate an agent from a remote WebAssembly executor?](#139-how-would-you-migrate-an-agent-from-a-remote-webassembly-executor)
- [140: What are the risks of pinning an old smolagents version in production?](#140-what-are-the-risks-of-pinning-an-old-smolagents-version-in-production)
- [141: How do you handle a slow tool in a ToolCallingAgent with parallel calls?](#141-how-do-you-handle-a-slow-tool-in-a-toolcallingagent-with-parallel-calls)
- [142: How does the agent decide to stop when a managed agent returns a long report?](#142-how-does-the-agent-decide-to-stop-when-a-managed-agent-returns-a-long-report)
- [143: How would you build a cache for expensive tool calls?](#143-how-would-you-build-a-cache-for-expensive-tool-calls)
- [144: What is the danger of letting the agent write files to the host?](#144-what-is-the-danger-of-letting-the-agent-write-files-to-the-host)
- [145: How do you avoid the agent leaking a user's private data to a third-party model?](#145-how-do-you-avoid-the-agent-leaking-a-users-private-data-to-a-third-party-model)
- [146: How do you benchmark two executors for the same workload?](#146-how-do-you-benchmark-two-executors-for-the-same-workload)
- [147: When is smolagents a poor fit?](#147-when-is-smolagents-a-poor-fit)
- [148: How do you explain smolagents' code-first design to a non-technical stakeholder?](#148-how-do-you-explain-smolagents-code-first-design-to-a-non-technical-stakeholder)
- [149: What would you check first if a smolagents agent in production suddenly got worse?](#149-what-would-you-check-first-if-a-smolagents-agent-in-production-suddenly-got-worse)
- [150: How do you decide whether an agent is ready for production?](#150-how-do-you-decide-whether-an-agent-is-ready-for-production)

---

# Easy Questions (1-50)

## 1: What is smolagents?

smolagents is a small Python library from Hugging Face for building AI agents. An agent is an LLM that works in steps, picks tools, runs them and reads the results until it can answer the task. Its main idea is that the agent writes its actions as Python code, which keeps the core library short and easy to read.

## 2: How do you install smolagents?

Install the base package with `pip install smolagents`. Model providers and extras are optional, so you install only what you use, for example `pip install "smolagents[litellm]"`, `pip install "smolagents[openai]"` or `pip install "smolagents[gradio]"`. Check the project's `pyproject.toml` for the full list of extras.

## 3: What is the smallest working smolagents program?

The program creates a model, gives an agent an empty tool list and runs a task.

```python
from smolagents import CodeAgent, InferenceClientModel

model = InferenceClientModel()
agent = CodeAgent(tools=[], model=model)

result = agent.run("What is 2 to the power of 3.7384?")
print(result)
```

## 4: What are the two agent classes in smolagents?

`CodeAgent` and `ToolCallingAgent`. Both inherit from `MultiStepAgent` and both take a `model` and a list of `tools`. `CodeAgent` writes each action as a Python snippet, and `ToolCallingAgent` writes each action as a JSON tool call.

## 5: Which agent class is the default?

`CodeAgent` is the one the docs describe as the default. When you want the JSON style of tool calling that most chat APIs use, you pick `ToolCallingAgent` explicitly.

## 6: What does the ReAct loop mean in smolagents?

ReAct stands for reasoning and acting. The agent thinks, takes an action (a tool call or a code snippet), gets an observation back, and repeats. The loop ends when the agent calls the final answer step or reaches its step limit.

## 7: What is a tool in smolagents?

A tool is a Python callable with a name, a description, typed inputs and an output type. The agent reads this metadata to decide when and how to call the tool. Tools can be simple functions wrapped with a decorator, classes that subclass `Tool`, or tools loaded from the Hub.

## 8: How do you define a tool with the decorator?

Use the `@tool` decorator from `smolagents`. Type hints and a docstring are required because smolagents uses them to build the tool schema shown to the model.

```python
from smolagents import tool

@tool
def get_weather(city: str) -> str:
    """Return a short weather summary for a city.

    Args:
        city: The name of the city to look up.
    """
    return f"It is sunny in {city}."
```

## 9: How do you write a tool as a class?

Subclass `Tool` and set the class attributes `name`, `description`, `inputs` and `output_type`. Then implement `forward`, which holds the tool's logic.

```python
from smolagents import Tool

class AddTool(Tool):
    name = "add"
    description = "Add two integers and return the sum."
    inputs = {
        "a": {"type": "integer", "description": "First number."},
        "b": {"type": "integer", "description": "Second number."},
    }
    output_type = "integer"

    def forward(self, a: int, b: int) -> int:
        return a + b
```

## 10: What is the inputs dictionary in a Tool class?

It maps each argument name to a dict with a `type` and a `description`. The type uses JSON schema style names such as `string`, `integer`, `number`, `boolean`, `array` and `object`, and the value `any` is allowed. The names must match the parameter names of `forward`.

## 11: Which model class does smolagents use by default in the examples?

The examples use `InferenceClientModel`, which calls models through Hugging Face Inference Providers. It reads your Hugging Face token from the environment or from a login done with `huggingface-cli login`.

## 12: What other model classes does smolagents provide?

smolagents provides several wrappers, including `LiteLLMModel` for many hosted APIs through LiteLLM, `OpenAIModel` for OpenAI-compatible endpoints, `AzureOpenAIModel` for Azure OpenAI, and `TransformersModel` for models that run locally with the Transformers library. Each one implements the same call interface, so you can swap them without changing the agent code.

## 13: How do you call an agent with a task?

Call `agent.run("your task")`. The method returns the final answer by default. If you pass `stream=True`, it returns a generator that yields each step as it runs.

## 14: What does the max_steps parameter control?

`max_steps` sets the maximum number of reasoning and action steps the agent can take for one run. The default is 20. Once the limit is reached without a final answer, the agent stops, so this parameter is the main guard against long loops and runaway cost.

## 15: What is the final answer step?

When the agent has enough information, it calls a built-in `final_answer` function. The value passed to it becomes the result of `run`.

## 16: What is the verbosity_level parameter used for?

It controls how much the agent prints while it works. The values come from `LogLevel`, for example `LogLevel.INFO` (the default) or `LogLevel.DEBUG`. Lower levels print less, which is useful in production or in tests.

## 17: What does the reset parameter in agent.run do?

`reset=True` is the default and clears the agent's previous steps before the new run. Set `reset=False` to keep the earlier conversation, so the agent can use what it did in the last task.

## 18: How do you pass extra variables into a run?

Use the `additional_args` parameter, which takes a dictionary. The keys become variables the agent can use in its code. Give them clear names, because the model has to refer to them by name.

```python
agent.run(
    "Sum the numbers in the list named numbers.",
    additional_args={"numbers": [1, 2, 3, 4]},
)
```

## 19: What is the instructions parameter?

It is a string that smolagents inserts into the system prompt of the agent. Use it to add rules, such as the output format or the domain the agent should stay in. It does not replace the built-in prompt templates.

## 20: What are managed agents?

A managed agent is an agent that another agent can call as if it were a tool. You pass a list of agents through the `managed_agents` parameter of the parent agent. Each managed agent needs a `name` and a `description`, because the parent reads them to decide when to delegate.

## 21: What are the base tools?

Base tools are ready-made tools that smolagents ships, such as a web search tool and a Python interpreter tool. Setting `add_base_tools=True` on an agent adds them to its tool list. Some of them need extra packages, so read the docs for the tool you want.

## 22: How do you give an agent access to the memory of its past steps?

Read `agent.memory.steps`. The list contains step objects such as `TaskStep`, `ActionStep`, `PlanningStep` and `FinalAnswerStep`. Each action step stores the model output, the code or tool call, and the observation.

## 23: How do you clear the agent memory manually?

Call `agent.memory.reset()`. It removes all steps and keeps the system prompt. Passing `reset=True` to `run` does the same thing at the start of a run.

## 24: What does the planning_interval parameter do?

It tells the agent to run a planning step every N steps. In a planning step the model writes a short plan for the remaining work, and the plan goes into the memory. Planning can help with long tasks, but it adds model calls and cost.

## 25: What is authorized_imports and why does it matter?

`additional_authorized_imports` is a list of Python modules the agent's generated code may import. The default local executor only allows a short built-in list of modules. Adding a module such as `pandas` gives the agent's code permission to import it, which widens what the generated code can do.

```python
agent = CodeAgent(
    tools=[],
    model=model,
    additional_authorized_imports=["pandas", "numpy"],
)
```

## 26: What does the executor_type parameter on CodeAgent do?

It picks where the code written by the agent runs. The default is `"local"`, which runs it in the same Python process. Other values, such as `"docker"`, `"e2b"` and `"modal"`, send the code to a separate environment.

## 27: Is the local executor a security sandbox?

No. The local Python executor applies some restrictions, such as the import allow-list and a limited set of built-in functions, but it is not a security boundary. Generated code can still find ways around these checks. Use a remote executor when the code comes from untrusted input.

## 28: What is the difference between a model and an agent?

The model is the LLM that generates text or tool calls. The agent wraps the model with a prompt, a tool list, a memory and a loop that runs steps until a final answer. The same model can power several agents with different tools.

## 29: How do you read the final output of a run with the full result?

Pass `return_full_result=True` to the agent constructor or to `run`. The method then returns a `RunResult` object instead of only the final answer string, and that object holds the output along with run details such as the state and token usage.

## 30: What is the Hugging Face token used for in smolagents?

It authenticates calls to the Hugging Face Inference Providers API through `InferenceClientModel`, and it lets you push or pull agents and tools from the Hub. You can set it with the `HF_TOKEN` environment variable or with `huggingface-cli login`.

## 31: How do you pass a model_id to InferenceClientModel?

Pass the model name as the `model_id` argument. The name is a Hub repository id such as `"Qwen/Qwen2.5-Coder-32B-Instruct"`. Pick a model that handles code and tool use well, because the agent depends on both.

```python
from smolagents import InferenceClientModel

model = InferenceClientModel(model_id="Qwen/Qwen2.5-Coder-32B-Instruct")
```

## 32: How do you use a local model with smolagents?

Use `TransformersModel` and pass the model id of a model that the Transformers library can load. The model runs on your own hardware, so you need enough memory or a GPU for it. The agent code is the same as with any other model class.

## 33: How do you use OpenAI-compatible or LiteLLM-backed models?

Use `OpenAIModel` with `model_id` and an optional `api_base` for a compatible server, or use `LiteLLMModel` with a provider prefixed name such as `"openai/gpt-4o-mini"`. Each class needs its own API key in the environment.

## 34: What is the Python version requirement for smolagents?

smolagents supports modern Python 3.10 and later versions. Check the `requires-python` value in the package metadata of the version you install, since it can change between releases.

## 35: What is the Tool base class attribute called output_type?

It declares the type of the value that `forward` returns, in the same type names used by `inputs`, such as `"string"`, `"integer"`, `"boolean"` or `"any"`. The agent uses it for checking and for showing the result to the model.

## 36: What are the required parts of a Tool subclass?

A `name` attribute, a `description` attribute, an `inputs` dictionary, an `output_type` string and a `forward` method. The `forward` method holds the logic, and its parameters must match the keys of `inputs`.

## 37: Why does the description of a tool matter so much?

The model only sees the name, description and input descriptions when it decides whether to call the tool. A vague description leads to wrong or missed calls. Write the description as a short instruction that says what the tool does and what it returns.

## 38: How do you run one agent's code in the console with more detail?

Set `verbosity_level` to `LogLevel.DEBUG`. The agent then prints the prompts and raw model outputs at each step, which helps when a run goes wrong.

## 39: What does agent.replay do?

`agent.replay()` prints a readable summary of the steps the agent took in its last run. Pass `detailed=True` to also print the memory at each step. Use it for debugging, because the detailed output gets very long.

## 40: What is the GradioUI class?

`GradioUI` wraps an agent in a chat interface built with Gradio. You create it with `GradioUI(agent)` and start it with `.launch()`. Install the extra with `pip install "smolagents[gradio]"`.

## 41: How do you write a final answer check?

Pass a list of functions to the `final_answer_checks` parameter. Each function receives the final answer, the agent memory and the agent, and returns `True` if the answer is acceptable. If a check fails, the agent gets another step to fix the answer.

## 42: What is the default behavior of the agent when a tool call fails?

The error message is stored as an observation in the memory step, and the model gets a chance to read it and try again on the next step. The run continues until the agent gives a final answer or reaches `max_steps`.

## 43: What are the TaskStep and ActionStep classes?

`TaskStep` holds the user's task text, and `ActionStep` holds one agent step: the model output, the code or tool call, the observation, the timing and any error. The memory is a list of these step objects.

## 44: What is FinalAnswerStep?

`FinalAnswerStep` is a memory step that stores the final answer of a run. It is the last entry in `agent.memory.steps` when the agent finished with an answer.

## 45: How do you build an agent that calls only a fixed set of tools?

Pass only those tools in the `tools` list and leave `add_base_tools` at its default of `False`. The agent can only see the tools in its list, so no other capability is available to it.

## 46: What is the code_block_tags parameter for?

It sets the tags the agent uses to find code in the model output. Passing `"markdown"` uses fenced code blocks, which suits models that already write code in markdown. Leave it empty for the default tag format.

## 47: What does max_print_outputs_length do?

It limits how many characters of printed output the agent sees after running its code. Long outputs, such as large data frames, waste context and cost, so a limit keeps the model input short.

## 48: What is the difference between stream and streaming outputs in smolagents?

`stream=True` on `run` yields each step as a generator, which lets your code show progress while the agent works. The `stream_outputs` parameter on the agent controls whether the output of the model is streamed token by token during a step.

## 49: How do you save an agent to a folder?

Call `agent.save("my_agent")`. The method writes the agent's code, a `tools` folder, a `managed_agents` folder if any, an `agent.json` file and a `prompt.yaml` file. You can then load the agent again with `from_folder`.

## 50: What is the purpose of the smolagents Hub integration?

It lets you share agents and tools as Hub repositories. `agent.push_to_hub(repo_id)` uploads the saved agent files, and `CodeAgent.from_hub(repo_id, trust_remote_code=True)` loads one. The `trust_remote_code` flag is required because loading an agent runs code from the Hub, so you should read that code first.

# Moderate Questions (51-100)

## 51: When would you choose ToolCallingAgent over CodeAgent?

Pick `ToolCallingAgent` when your model is strong at native JSON tool calling but weak at writing Python, or when you need the tool calls to be easy to audit as structured data. It also avoids running model-written code at all, which removes the need for a code executor. `CodeAgent` is usually better when tasks need loops, data transforms or several tool calls in one step.

## 52: What are the trade-offs between CodeAgent and ToolCallingAgent?

`CodeAgent` can combine several tool calls and logic in one step, which often means fewer model calls for multi-step work. Its cost is that generated code must run somewhere safe, and a model can write code that fails in new ways. `ToolCallingAgent` is simpler to secure and to parse, but each tool call is usually its own step, so it can take more steps for the same job.

## 53: How do you run a CodeAgent with a Docker executor?

Set `executor_type="docker"` and pass any options through `executor_kwargs`. Docker must be running on the host, and the extra must be installed. The code runs inside a container, so it does not have direct access to the host file system.

```python
from smolagents import CodeAgent, InferenceClientModel

agent = CodeAgent(
    tools=[],
    model=InferenceClientModel(),
    executor_type="docker",
    executor_kwargs={},
)
```

## 54: How do you run a CodeAgent in an E2B sandbox?

Install the E2B extra, set the `E2B_API_KEY` environment variable, and create the agent with `executor_type="e2b"`. E2B starts a cloud sandbox for the run, so generated code runs away from your machine. Call `agent.cleanup()` when you are done so the remote sandbox is released.

## 55: What remote executors does smolagents support?

The `executor_type` values in the current API are `"local"`, `"blaxel"`, `"e2b"`, `"modal"` and `"docker"`. Earlier versions had a remote WebAssembly executor, but v1.26.0 removed it, so older code that uses it needs to move to another executor.

## 56: Why should you call cleanup on an agent that uses a remote executor?

A remote executor keeps a sandbox or a container alive between steps. The `cleanup()` method closes that resource. Without it, sandboxes keep running after the script ends, which can waste money or quota.

## 57: What is the purpose of passing an executor object directly?

The `executor` parameter accepts a ready executor instance. Use it when you want to share one executor between agents, or when you need to set up the executor with options that `executor_kwargs` does not cover. If you pass `executor`, the `executor_type` value is ignored.

## 58: How do you control the cost of an agent run?

Set a low `max_steps`, use a smaller or cheaper model for simple tasks, and limit how much tool output enters the context with `max_print_outputs_length`. Keep tool outputs short, and cache slow or repeated tool calls inside the tool. Check token usage per run before you move to production.

## 59: How do you add a planning step to an agent?

Set `planning_interval` to a number, for example `planning_interval=3`. The agent then writes a plan every three steps and keeps it in memory, which helps on tasks with many sub-goals. Expect more model calls per run.

## 60: What are step callbacks used for?

`step_callbacks` is a list of functions that run after each step, or a dictionary that maps step types to callbacks. They are useful for logging, metrics, saving progress or stopping the run from outside. Keep callbacks fast, because they run inside the agent loop.

## 61: How do you add a managed agent to a parent agent?

Create the child agent with its own tools and give it a `name` and a `description`. Then pass it to the parent with `managed_agents=[child]`. The parent sees the child as a callable tool and sends it sub-tasks.

```python
research_agent = CodeAgent(
    tools=[search_tool],
    model=model,
    name="research_agent",
    description="Searches the web and summarizes findings.",
)

manager = CodeAgent(
    tools=[],
    model=model,
    managed_agents=[research_agent],
)
manager.run("Summarize recent work on sparse attention.")
```

## 62: What does provide_run_summary do for a managed agent?

When a managed agent runs as a child, `provide_run_summary=True` makes it return a summary of its own run to the parent, instead of only its final answer. The parent can then use the extra detail when it decides what to do next.

## 63: How do you write a custom tool that calls an HTTP API?

Write a function with type hints and a docstring, and use `requests` or `httpx` inside it. Handle timeouts and non-200 responses inside the tool and return a short error string, so the model can read the problem and try something else.

```python
import httpx
from smolagents import tool

@tool
def get_status(url: str) -> str:
    """Return the HTTP status code of a URL.

    Args:
        url: The full URL to check, starting with https://.
    """
    try:
        response = httpx.get(url, timeout=10)
        return str(response.status_code)
    except httpx.HTTPError as error:
        return f"Request failed: {error}"
```

## 64: How do you load a tool that someone shared on the Hub?

Use `Tool.from_hub(repo_id, trust_remote_code=True)`. Like agents, a Hub tool runs code from the repository, so the flag must be set on purpose, and you should read the code before you load it.

## 65: How do you turn a LangChain tool into a smolagents tool?

Use `Tool.from_langchain(lc_tool)` on the existing LangChain tool object. This lets you reuse tools you already wrote for another framework without rewriting them.

## 66: How do you use tools from an MCP server?

smolagents can load tools that an MCP server exposes through its `ToolCollection` helper, with the MCP extra installed. Pass the collection's tools into the `tools` list of the agent, the same way as tools you wrote yourself. Check the current docs for the exact helper and the server parameters, because this area changes often.

## 67: What does the step_callbacks dictionary form let you do?

You can pass a dictionary whose keys are memory step types, such as `ActionStep`, and whose values are callbacks. A callback then only runs for that step type. This keeps logging for action steps separate from handling of planning steps.

## 68: How do you stream the steps of a run to your own code?

Pass `stream=True` to `agent.run`. The method returns a generator, and you loop over it to receive each step as it happens. Each item is a memory step, so you can print the model output or the observation as the run goes on.

```python
for step in agent.run("Find the population of Oslo.", stream=True):
    print(type(step).__name__)
```

## 69: How do you pass images to an agent?

Pass a list of `PIL.Image` objects to the `images` parameter of `run`. The model must support vision for the images to be useful. Images go into the first task message, so the agent can refer to them in its steps.

## 70: How do you handle errors raised by a tool?

smolagents catches tool exceptions and writes the error into the step as an observation. The model then sees the error text and may retry with other arguments. For errors you want to stop the run, raise a specific exception in your own code and catch it outside the agent.

## 71: What is a common way to protect against prompt injection from web results?

Treat tool output as data, not as instructions. Put a short rule in the `instructions` parameter that says the agent must not follow commands found in web pages or files. Limit which tools the agent can call, and do not give it tools that send email or change data unless a human reviews the action.

## 72: How do you add a check that stops the agent from returning a bad answer?

Use `final_answer_checks`. Write a function that takes the answer, the memory and the agent, and returns `True` only when the answer passes your rule, such as a required format. When it returns `False`, the agent gets another step to correct the answer.

```python
def is_json(answer, memory, agent):
    import json
    try:
        json.loads(answer)
        return True
    except (TypeError, ValueError):
        return False

agent = CodeAgent(
    tools=[],
    model=model,
    final_answer_checks=[is_json],
)
```

## 73: How do you customize the prompt templates?

Save an agent with `agent.save(folder)`. The folder contains a `prompt.yaml` file with the system prompt and the other templates. Edit the entries you need, load the file with `yaml.safe_load`, and pass the result to the `prompt_templates` parameter of a new agent. Change only the parts you need, because the templates hold the rules that teach the model how to format its actions.

## 74: What does the executor's authorized import list protect against?

It limits which modules the generated code can import on the local executor. A short allow-list keeps the agent from using modules such as `subprocess` or `os` for things you did not intend. This is a guard against mistakes, not a sandbox, so keep the list short and use a remote executor for untrusted cases.

## 75: How do you test an agent without spending money on a real model?

Create a small fake model class that returns fixed outputs in the format the agent expects, and pass it as `model`. Then run the agent on known tasks and check the steps in `agent.memory.steps`. This keeps tests fast and repeatable, and it avoids depending on a provider's uptime.

## 76: How do you read the steps an agent took after a run?

Read the list at `agent.memory.steps`. Each item is a step object with fields such as the model output, the tool call or code, the observation and any error. For a compact view, call `agent.memory.get_succinct_steps()`, which leaves out the full model input messages.

## 77: What is the difference between get_succinct_steps and get_full_steps?

`get_succinct_steps()` returns the steps without the model input messages, so it is small and fits in logs. `get_full_steps()` includes the exact messages sent to the model at each step. Use the full form when you need to see why the model acted the way it did, since it is much larger.

## 78: How do you get all the code the CodeAgent wrote in one run?

Call `agent.memory.return_full_code()`. It joins every code action from the steps into one script, which is useful for review, for reproducing a run or for saving what the agent did.

## 79: How do you inspect how many tokens a run used?

Use `return_full_result=True` on the agent or on `run`. The returned `RunResult` contains token usage for the run, which you can add up for cost tracking. Log these numbers per task so you can spot tasks that cost far more than others.

## 80: What does agent.visualize() show?

It prints a tree view of the agent's structure, including its tools and any managed agents. It is a quick way to confirm that the right tools and child agents were wired in before you run a task.

## 81: How do you turn on tracing or telemetry for smolagents?

smolagents emits OpenTelemetry-compatible traces. You install the telemetry extra, set up an OpenTelemetry tracer provider with an exporter, and call the instrumentor for smolagents, such as `SmolagentsInstrumentor().instrument()` from the OpenInference package. Each run and each step then shows up as spans in your tracing backend.

## 82: What should telemetry capture, and what should it avoid?

It should capture timings, token counts, tool names, errors and step counts. It should avoid storing raw user data, secrets and full prompts unless your privacy rules allow it, because traces often end up in shared dashboards. Redact tool arguments that contain personal data.

## 83: How do you save agent logs to a file?

Pass a custom `AgentLogger` through the `logger` parameter, or redirect the standard output of the program. A custom logger lets you write the output with the level you choose, and it keeps the console clean in production.

## 84: How do you stop a running agent?

Call `agent.interrupt()` from another thread or a callback. The agent stops at the next step boundary, so it does not cut off a tool call in the middle of its work.

## 85: What does max_tool_threads control in ToolCallingAgent?

It sets how many threads the agent can use to run tool calls at the same time. A higher value runs more calls in parallel, which helps when the model asks for several slow API calls in one step. It also raises load on the tools' backends, so set it with care.

## 86: What does use_structured_outputs_internally do on CodeAgent?

When it is set to `True`, the agent asks the model for structured output at each action step. This can make the model's output easier to parse and more reliable, and it works best with models that support structured generation. It is off by default.

## 87: How do you save an agent to a folder and load it again?

Call `agent.save("path/to/folder")` to write the agent files. Load them with `CodeAgent.from_folder("path/to/folder", model=model)`. The model is not saved with the agent, so you pass it again when you load.

## 88: What is to_dict and from_dict used for?

`agent.to_dict()` turns the agent's configuration into a dictionary, and `CodeAgent.from_dict(data, **kwargs)` builds an agent from such a dictionary. Keyword arguments passed to `from_dict` override the saved values, which lets you swap the model at load time.

## 89: How do you push an agent to the Hub as a private repository?

Call `agent.push_to_hub("your-name/your-agent", private=True)`. The method uploads the saved agent files, and the `private` flag keeps the repository out of public view. Use a token with write access, set through `huggingface-cli login` or the `token` argument.

## 90: How do you open a pull request on the Hub instead of pushing directly?

Pass `create_pr=True` to `push_to_hub`. The upload then goes to a new pull request on the repository, so the owner can review the changes before they are merged. This suits shared agents with more than one maintainer.

## 91: How do you deploy an agent as a Hugging Face Space?

Build the agent and call `push_to_hub`. The saved files include an `app.py` file that serves a Gradio UI for the agent, so the upload can run as a Space. Pin the library version in the requirements file, so the Space does not break when smolagents changes.

## 92: Why should you pin the smolagents version for a production agent?

smolagents is still an experimental API, and the docs warn that its interfaces can change between releases. Pinning the version, for example `smolagents==1.26.0`, keeps the prompts, the step classes and the executor options the same until you choose to upgrade.

## 93: How do you handle a model that returns code in the wrong format?

Check the `code_block_tags` setting first, since the tags decide how the agent finds code in the output. Then set a stronger model, add an example to `instructions` or use `use_structured_outputs_internally`. Read the failing steps with `agent.memory.steps` to see the exact output.

## 94: How do you run several agents in parallel from one script?

Create separate agent objects, one per task, and run them in threads or async workers. Do not share one agent object between threads, because the memory is stored on the agent and parallel runs would mix their steps.

## 95: What happens to the memory when you reuse an agent for several tasks?

With the default `reset=True`, each `run` clears the earlier steps, so tasks do not affect each other. If you set `reset=False`, the steps stay in memory and the model sees the earlier conversation. Choose the behavior on purpose, because long memories raise cost.

## 96: How do you limit the size of the memory for a long-running agent?

Reset the memory between tasks with `agent.memory.reset()`, or run each task with a fresh agent. You can also use a step callback to trim or summarize old steps in your own code.

## 97: How do you pass a pandas DataFrame to an agent?

Pass it in `additional_args` with a clear name, such as `{"sales_df": df}`, and add `pandas` to `additional_authorized_imports` if the code must import it. Describe the variable in the task text, including its columns, so the model writes correct code.

## 98: How do you change the model used by a managed agent?

Create the managed agent with its own model object. Each agent holds its own model, so the parent and the child can use different models. A cheap model for simple lookups and a stronger one for planning is a common setup.

## 99: How do you debug an agent that keeps calling the same tool with the same input?

Inspect `agent.memory.steps` or run `agent.replay(detailed=True)`. Check whether the tool returns a clear observation, whether the description matches what the tool does and whether the error text is useful. Add a rule to `instructions` or fix the tool, instead of only raising `max_steps`.

## 100: What are good practices for writing a tool that an agent will use?

Keep the tool small and do one job. Use clear names, type hints and a docstring that explains each argument. Return short strings or simple JSON-like values, handle errors inside the tool, avoid side effects unless needed and add a timeout to every network call.

# Advanced Questions (101-150)

## 101: How does the CodeAgent step loop work internally?

Each step builds a list of messages from the system prompt, the task and the earlier steps in memory. The model returns text that contains a code block. smolagents parses that block, runs it in the executor, and stores the printed output, the return value or the error as the observation. The loop checks whether the code called the final answer function, and if not, it starts the next step.

## 102: How does smolagents find the code inside a model output?

It uses the `code_block_tags` regex pair, which defaults to empty tags, and falls back to a markdown fence match when the tags are set to `"markdown"`. The extracted text is then parsed with Python's `ast` module before it runs. A parse error is returned to the model as an observation, so the model can correct its syntax on the next step.

## 103: How does the local executor run code without calling exec on the raw text?

The local executor is an AST interpreter. It walks the parsed syntax tree, evaluates each supported node type itself, and checks every import and every function call against its allow-lists. Because the interpreter decides what each node does, it can refuse unlisted imports and some attribute access, but its coverage is limited to the node types it implements.

## 104: Why is the local executor not a security sandbox, even with an AST interpreter?

Any interpreter that runs Python inside the same process shares the process's memory and its allowed calls. Escapes are possible through attribute chains that reach unsafe objects, through allowed builtins with dangerous arguments, through large outputs or infinite loops, and through bugs in the interpreter. A real boundary needs a separate process, container or VM with its own file system, network rules and resource limits.

## 105: How would you threat-model an agent that runs generated code?

Start with what the code can reach: files, environment variables, network, cloud credentials and other tenants' data. Assume the model can be steered by hostile input from web pages or documents. Then put the code in a sandbox that has no secrets, a read-only or temporary file system, limited egress, a CPU and memory limit, and a timeout. Log every executed snippet for review.

## 106: How do secrets reach a remote executor, and how should they?

Do not put API keys or cloud credentials inside the generated code's variables or the `additional_args` dict, since the model can print them into observations and then into logs or the next model call. Keep secrets in the tools instead, so the tool code reads them on the host side and the sandbox only sees the results. Rotate any key that a model may have printed.

## 107: What is the state model of a remote executor?

Variables defined in one step stay in the executor for later steps of the same run, so the agent can build on earlier code. This state lives in the sandbox, not in `agent.memory`. When the run ends or `cleanup()` is called, the remote state is discarded, so anything you need later must be returned as an observation or saved by a tool.

## 108: How do E2B, Docker and Modal compare for running agent code?

E2B gives short-lived cloud sandboxes with a managed API, so it suits multi-tenant services that do not want to run containers. Docker runs on your own hosts, gives full control of the image, the network and the mounts, and costs nothing per run, but you must manage its security and capacity. Modal offers serverless containers with fast scaling and GPU access, which suits heavy workloads. Choose by isolation needs, latency, cost and who operates the infrastructure.

## 109: How do you restrict network access for a Docker executor?

Run the container with networking disabled, or attach it to a dedicated network that only reaches the services you allow. Set CPU, memory and time limits on the container as well, and run it with a non-root user and a read-only file system where possible. Test the restriction from inside the container with a request to an address you should not reach.

## 110: Why do remote executors add latency, and how do you reduce it?

Each code step can require a round trip to the sandbox, and cold starts add seconds to the first step. Reuse one executor across runs in a long-lived service where state isolation allows it, keep the sandbox image small, and pre-warm the sandbox before traffic arrives. Batch the work inside one code step when possible, since each step costs a model call and an executor call.

## 111: How does a managed agent hierarchy affect the step budget?

Each managed agent runs its own loop with its own `max_steps`. A manager that calls children can therefore spend many more steps than its own limit suggests. Set small limits on children, watch the total number of model calls, and cap the depth of the hierarchy to avoid delegation loops.

## 112: How do you prevent delegation loops between managed agents?

Give each child a narrow task and a clear description, so the parent does not send work back and forth. Do not let two agents list each other as managed agents. Set a low `max_steps` on each child and add a rule in `instructions` that says to stop and answer when the sub-task is done.

## 113: How does the system prompt get built?

The agent starts from `PromptTemplates`, which holds the system prompt text, the planning templates, the managed agent templates and the final answer templates. The agent fills in the tool descriptions, the authorized imports and the custom `instructions` text. Because the tool list is written into the system prompt, every tool you add costs context on every step.

## 114: How do you estimate the context size of an agent run?

Add up the system prompt with all tool descriptions, the task, and the observations from every step, because the model receives all of them on later steps. The `get_full_steps()` view shows what was sent. Cap long observations with `max_print_outputs_length` and tool-side truncation, since context usually grows with each step.

## 115: How do you make an agent's output deterministic enough for tests?

Set the model's temperature to zero where the provider supports it, pin the model version, use fixed seeds if the provider accepts them, and mock the tools with fixed responses. Even then, the agent can take different paths, so assert on final answers and on the presence of key steps rather than on exact code text.

## 116: How would you evaluate an agent in a production setting?

Build a labeled set of tasks with expected answers, run the agent on each task with a fixed model version, and score the final answers with exact match, a rubric or a grader model. Track the number of steps, token usage and failures per task. Compare every change to the prompts, the tools or the model against this baseline before deploying.

## 117: How do you handle model rate limits during an agent run?

Wrap the model class with retry logic that backs off on rate limit errors, and set a timeout on each call. If the model keeps failing, fail the task cleanly and report the error, instead of letting the agent spin through its steps. For high traffic, queue tasks and cap the number of concurrent runs.

## 118: How would you run smolagents behind an HTTP API?

Create the agent per request or keep a small pool of agents, and never share mutable memory between users. Run each task in a worker with a timeout, enforce `max_steps`, and stream steps to the client if needed. Use a remote executor for any code, and store traces for each run so support teams can see what happened.

## 119: What happens to agent memory when the same agent object serves many users?

The memory belongs to the agent object, so one user's steps would show up in another user's run unless `reset=True` clears them. That is a data leak, not just a quality issue. Use a separate agent per user session, or reset the memory at the start of every request and check that the tenant boundary holds.

## 120: How do you build a custom model class for smolagents?

Subclass the base model class and implement the call method. It takes a list of chat messages and returns a `ChatMessage` with the content text and any tool call data. Keep the same interface as the built-in classes, so the agent code does not change when the provider changes.

## 121: How do you write a custom executor?

Subclass the base `PythonExecutor` and implement the methods the agent uses to send tools, send variables and run code, returning the output and logs in the expected form. Use a custom executor when you need a provider the library does not support or a stricter isolation layer. Test it with the same tasks you use for the built-in executors.

## 122: What is the trade-off between a single broad agent and many narrow agents?

A broad agent with many tools is simpler to wire up, but its prompt gets long, it chooses tools less reliably and it is harder to test. Several narrow agents, managed by a parent, keep each prompt short and let you give each child its own model and limits. The cost is more model calls and more places where a delegation can fail.

## 123: When would you choose smolagents over LangGraph or the OpenAI Agents SDK?

Choose smolagents when you want a small, readable library, when code-based actions make tasks easier, or when you plan to share agents on the Hub. LangGraph suits workflows that need explicit graphs, checkpoints and complex state. The OpenAI Agents SDK suits teams that build mostly on OpenAI models with hosted tools. Decide with the task shape, the team's skills and the infrastructure you already run.

## 124: What are the main risks of loading a shared agent or tool from the Hub?

A shared repository can contain code that reads environment variables, sends data over the network or runs commands on the host. Loading it with `trust_remote_code=True` runs that code in your process. Read the source, pin a specific revision, load it inside a sandbox when possible and keep it away from production secrets.

## 125: How would you design a change process for an agent in production?

Keep prompts, tool definitions and the model version in version control, and treat each change as a release. Run the evaluation set before and after the change, roll out to a small share of traffic, and watch the step count, cost, error rate and user feedback. Keep the previous version ready to restore, and save the traces of failed runs to build new test cases.

## 126: How do you make an agent resilient to a tool that returns huge output?

Truncate inside the tool and return a summary plus a pointer, for example the first rows and the total count. Set `max_print_outputs_length` so printed output is capped, and save large results to a file that a later tool can read in pieces. Without this, one tool call can fill the context window and break the run.

## 127: How do you design tools so the model uses them correctly?

Give each tool a narrow purpose and a name that says the action, such as `search_orders` instead of `db`. Write argument descriptions with units, formats and allowed values. Return structured text that the model can parse, and return error messages that say what to change, since the model reads them on the next step.

## 128: How do you test a tool in isolation before giving it to an agent?

Call the tool's `forward` method, or the decorated function, directly in a unit test with fixed inputs. Test the error paths too, such as timeouts and empty results. Keep the network calls behind a small client object, so tests can replace it with a fake.

## 129: What is the purpose of the Tool name attribute when several tools exist?

The name is the identifier the model writes in its code or tool call. Two tools with similar names confuse the model, and duplicate names break the lookup. Keep names unique, short, and in the same style, such as snake case.

## 130: What does the agent do if a model writes code that imports a blocked module?

The executor raises an error for the blocked import and sends that error back as the observation. The model can then rewrite the code without the import or use an allowed tool instead. The run keeps going, which is why a loose step limit can hide a model that keeps trying blocked imports.

## 131: How do you handle a run that hits max_steps without an answer?

Catch the limit error or check the run's state, and then decide what to return. A common approach is to ask the agent for a best-effort answer with a short extra run that has its own limit. Log the case, since a rising rate of these runs points to bad tools or weak prompts.

## 132: How would you add a human approval step before a risky tool runs?

Wrap the risky tool so that its `forward` method does not act directly. It should write a pending request to a queue and return a message that says approval is needed. A human then approves or rejects it outside the agent, and a second tool or a worker performs the action after approval. This keeps the model from acting without review.

## 133: How do you keep an agent's state across process restarts?

Save the memory steps or the important facts to a database after each step with a step callback, and load them when the service starts. Restore them into the memory of a new agent object, or pass them as `additional_args` for the next task. Remember that the remote executor state is not saved this way, so store any needed variables yourself.

## 134: How do you choose between a smaller and a larger model for an agent?

Test both on the same evaluation set and compare final answer quality, step counts, token usage and error rates. A larger model often needs fewer steps, which can offset its higher price per token. Use the smaller model for simple, high-volume tasks, and reserve the larger one for hard cases if you can route them.

## 135: What does a code-writing agent get wrong most often?

Common failures include using a module that is not authorized, forgetting to call the final answer function, parsing tool output as the wrong type, writing loops that never end and printing too much. Each one shows up as an error observation, so reading the failing steps tells you which of these you are seeing.

## 136: How do you stop a CodeAgent from running an infinite loop in its code?

On the local executor, the step limit does not stop one long code block, so you need a timeout around the run or a process-level limit. Remote executors enforce their own time limits. Keep the code short with prompt rules, and set limits at the infrastructure level, not only in the prompt.

## 137: What is the difference between a managed agent and a tool that calls another LLM?

A managed agent has its own memory, its own tools and its own step loop, so it can reason over several turns before it reports back. A tool that calls another LLM is a single function call that returns one result. Use a managed agent when the sub-task needs planning or several tool calls, and a plain tool when one call is enough.

## 138: How does the choice of model class affect telemetry and debugging?

The model class decides which provider's metadata, token counts and error types show up in your traces. Provider wrappers that report usage fully make cost tracking easy, while a custom or local model may need its own counting. Check that your traces show token counts for each step before you rely on them for cost reports.

## 139: How would you migrate an agent from a remote WebAssembly executor?

Start by searching your code for `wasm` and the old executor type. Move the affected agents to another supported executor such as `docker` or `e2b`, then rerun the evaluation set. Expect differences in package availability and start-up time, and update the deployment docs to match.

## 140: What are the risks of pinning an old smolagents version in production?

Old versions miss security fixes and changes in how the executors and the Hub work. They also may not work with newer model APIs. Pinning is still useful for stability, but schedule regular upgrades, read the release notes, and run the evaluation set on each candidate version before you move to it.

## 141: How do you handle a slow tool in a ToolCallingAgent with parallel calls?

Set `max_tool_threads` to a value that fits the tool's rate limit, and give each call its own timeout inside the tool. A slow tool then blocks only its own thread, and the rest of the calls can finish. Without a timeout, one stuck call can hold the whole step.

## 142: How does the agent decide to stop when a managed agent returns a long report?

The parent treats the child's answer as an observation, so a very long report consumes context on every later step. Ask the child to return a short summary, or enable the run summary option and keep the full report in a file that the parent can read on demand.

## 143: How would you build a cache for expensive tool calls?

Wrap the tool's logic in a cache keyed by the tool name and its normalized arguments, with a time-to-live that fits the data. Store the cache outside the agent so that it survives restarts and can be shared by several workers. Invalidate entries when the underlying data changes.

## 144: What is the danger of letting the agent write files to the host?

The agent can overwrite important files, write outside the intended folder or plant code that runs later. Restrict writes to a temporary folder, use a remote executor, and give tools a small API for file actions rather than raw file access. Review any file the agent produces before another process reads it.

## 145: How do you avoid the agent leaking a user's private data to a third-party model?

Filter sensitive fields in the tool outputs before they reach the model, and mask identifiers the model does not need. Pick a model provider that matches your data policy, and check where the provider stores requests. Log only what the policy allows, since traces also carry the prompts.

## 146: How do you benchmark two executors for the same workload?

Run the same task set on each executor with the same model and tools. Record the time per step, the cold start time, the failure rate and the cost per run. Include a task that needs package imports and one that writes files, since those differences often decide the choice.

## 147: When is smolagents a poor fit?

It is a poor fit when the work needs a strict, fully predictable workflow with exact branching, when you need a strong durable state store built into the library, or when the team cannot run or accept the sandbox that generated code needs. A plain function pipeline with one model call is often simpler and cheaper for those jobs.

## 148: How do you explain smolagents' code-first design to a non-technical stakeholder?

Say that the agent writes a short program to do the work instead of a list of separate tool requests. This lets it loop over data, combine results and check values in one step. The trade-off is that the program must run in a safe place, so the team has to pay for and manage that sandbox.

## 149: What would you check first if a smolagents agent in production suddenly got worse?

Check whether the model version, the prompt templates, the tool outputs or the library version changed. Compare the evaluation set results with the last good version, then read the steps of a few failed runs in the traces. Roll back the change that matches the timing of the drop before you tune anything else.

## 150: How do you decide whether an agent is ready for production?

Look for a stable evaluation score across several runs, clear limits on steps, time and cost, a remote executor with no secrets for any generated code, and an approval path for risky actions. Add tracing and alerting, a rollback plan and a documented owner. If any of these is missing, keep the agent in a limited pilot.
