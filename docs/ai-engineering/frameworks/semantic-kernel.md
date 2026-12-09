# Semantic Kernel Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Semantic Kernel for Python 1.48 (the current PyPI release as of December 2026) and the .NET SDK. Semantic Kernel has no JavaScript SDK, so the code examples are in Python, with C# where it is the more common form. For new agent projects, check the note on Microsoft Agent Framework in the questions that cover agents.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Semantic Kernel?](#1-what-is-semantic-kernel)
- [2: Which languages does Semantic Kernel support?](#2-which-languages-does-semantic-kernel-support)
- [3: What is the Kernel?](#3-what-is-the-kernel)
- [4: How do you install Semantic Kernel for Python?](#4-how-do-you-install-semantic-kernel-for-python)
- [5: What is an AI service in Semantic Kernel?](#5-what-is-an-ai-service-in-semantic-kernel)
- [6: How do you create a kernel and call an OpenAI chat model in Python?](#6-how-do-you-create-a-kernel-and-call-an-openai-chat-model-in-python)
- [7: What is a plugin in Semantic Kernel?](#7-what-is-a-plugin-in-semantic-kernel)
- [8: How do you expose a Python method as a kernel function?](#8-how-do-you-expose-a-python-method-as-a-kernel-function)
- [9: What is the difference between a native function and a prompt function?](#9-what-is-the-difference-between-a-native-function-and-a-prompt-function)
- [10: How do you add a prompt function to the kernel?](#10-how-do-you-add-a-prompt-function-to-the-kernel)
- [11: How do you invoke a function in Semantic Kernel?](#11-how-do-you-invoke-a-function-in-semantic-kernel)
- [12: What does invoke_prompt do?](#12-what-does-invoke_prompt-do)
- [13: What is KernelArguments?](#13-what-is-kernelarguments)
- [14: What is the template syntax for prompts?](#14-what-is-the-template-syntax-for-prompts)
- [15: What is ChatHistory used for?](#15-what-is-chathistory-used-for)
- [16: What are prompt execution settings?](#16-what-are-prompt-execution-settings)
- [17: What is function calling in Semantic Kernel?](#17-what-is-function-calling-in-semantic-kernel)
- [18: What is a ChatCompletionAgent?](#18-what-is-a-chatcompletionagent)
- [19: What is a service ID?](#19-what-is-a-service-id)
- [20: How should you store API keys for Semantic Kernel apps?](#20-how-should-you-store-api-keys-for-semantic-kernel-apps)
- [21: What is a text embedding service?](#21-what-is-a-text-embedding-service)
- [22: What is a vector store in Semantic Kernel?](#22-what-is-a-vector-store-in-semantic-kernel)
- [23: How do you stream a response from a prompt?](#23-how-do-you-stream-a-response-from-a-prompt)
- [24: How do you create a kernel in C#?](#24-how-do-you-create-a-kernel-in-c)
- [25: How do you define a plugin in C#?](#25-how-do-you-define-a-plugin-in-c)
- [26: What happened to planners in Semantic Kernel?](#26-what-happened-to-planners-in-semantic-kernel)
- [27: How do you add a Python class as a plugin, and why give it a name?](#27-how-do-you-add-a-python-class-as-a-plugin-and-why-give-it-a-name)
- [28: How are prompt function folders laid out?](#28-how-are-prompt-function-folders-laid-out)
- [29: What does a FunctionResult contain?](#29-what-does-a-functionresult-contain)
- [30: How do you pass several inputs to one prompt function?](#30-how-do-you-pass-several-inputs-to-one-prompt-function)
- [31: What happens if you invoke a function when no chat service is registered?](#31-what-happens-if-you-invoke-a-function-when-no-chat-service-is-registered)
- [32: What do FunctionChoiceBehavior.Required and FunctionChoiceBehavior.None do?](#32-what-do-functionchoicebehaviorrequired-and-functionchoicebehaviornone-do)
- [33: How do you use Azure OpenAI instead of OpenAI in Python?](#33-how-do-you-use-azure-openai-instead-of-openai-in-python)
- [34: What is the difference between the OpenAI and Azure OpenAI settings?](#34-what-is-the-difference-between-the-openai-and-azure-openai-settings)
- [35: How do you add an Azure OpenAI chat service in C#?](#35-how-do-you-add-an-azure-openai-chat-service-in-c)
- [36: How do you turn on logging in a Python Semantic Kernel app?](#36-how-do-you-turn-on-logging-in-a-python-semantic-kernel-app)
- [37: What is dependency injection in the .NET kernel?](#37-what-is-dependency-injection-in-the-net-kernel)
- [38: What is the Process Framework in Semantic Kernel?](#38-what-is-the-process-framework-in-semantic-kernel)
- [39: What is AgentGroupChat?](#39-what-is-agentgroupchat)
- [40: What is an agent thread?](#40-what-is-an-agent-thread)
- [41: What is the NuGet package for the .NET SDK?](#41-what-is-the-nuget-package-for-the-net-sdk)
- [42: What is the minimum Python version for Semantic Kernel?](#42-what-is-the-minimum-python-version-for-semantic-kernel)
- [43: What is a filter in Semantic Kernel?](#43-what-is-a-filter-in-semantic-kernel)
- [44: Why does tokenization matter for cost and limits?](#44-why-does-tokenization-matter-for-cost-and-limits)
- [45: What is a hallucination, and how does Semantic Kernel help reduce it?](#45-what-is-a-hallucination-and-how-does-semantic-kernel-help-reduce-it)
- [46: What is an embedding dimension?](#46-what-is-an-embedding-dimension)
- [47: How do you call a plugin function from C#?](#47-how-do-you-call-a-plugin-function-from-c)
- [48: What is grounding?](#48-what-is-grounding)
- [49: How do you keep an agent from answering questions outside its scope?](#49-how-do-you-keep-an-agent-from-answering-questions-outside-its-scope)
- [50: What is Microsoft Agent Framework, and how does it relate to Semantic Kernel?](#50-what-is-microsoft-agent-framework-and-how-does-it-relate-to-semantic-kernel)

### Moderate Questions (51-100)

- [51: How do you limit which plugins or functions the model can call?](#51-how-do-you-limit-which-plugins-or-functions-the-model-can-call)
- [52: How do you write a plugin function that calls an HTTP API?](#52-how-do-you-write-a-plugin-function-that-calls-an-http-api)
- [53: Do kernel functions have to be async?](#53-do-kernel-functions-have-to-be-async)
- [54: How do you get structured output from a model in Semantic Kernel?](#54-how-do-you-get-structured-output-from-a-model-in-semantic-kernel)
- [55: How do you handle errors inside a plugin function?](#55-how-do-you-handle-errors-inside-a-plugin-function)
- [56: How do you control how many function-call rounds the model can run?](#56-how-do-you-control-how-many-function-call-rounds-the-model-can-run)
- [57: How do you save chat history between requests?](#57-how-do-you-save-chat-history-between-requests)
- [58: How do you keep a long chat history under the token limit?](#58-how-do-you-keep-a-long-chat-history-under-the-token-limit)
- [59: Can one kernel serve many users at the same time?](#59-can-one-kernel-serve-many-users-at-the-same-time)
- [60: How do you unit test code that calls the model?](#60-how-do-you-unit-test-code-that-calls-the-model)
- [61: Why would you use two chat services in one kernel?](#61-why-would-you-use-two-chat-services-in-one-kernel)
- [62: How do you use a local model with Semantic Kernel?](#62-how-do-you-use-a-local-model-with-semantic-kernel)
- [63: How do you monitor Semantic Kernel calls?](#63-how-do-you-monitor-semantic-kernel-calls)
- [64: How do you store and search embeddings with a vector store?](#64-how-do-you-store-and-search-embeddings-with-a-vector-store)
- [65: What are the trade-offs between Azure AI Search and an in-memory vector store?](#65-what-are-the-trade-offs-between-azure-ai-search-and-an-in-memory-vector-store)
- [66: How do you build a simple RAG flow with Semantic Kernel?](#66-how-do-you-build-a-simple-rag-flow-with-semantic-kernel)
- [67: What is chunking, and why does it matter for retrieval?](#67-what-is-chunking-and-why-does-it-matter-for-retrieval)
- [68: How do you choose the number of search results to send to the model?](#68-how-do-you-choose-the-number-of-search-results-to-send-to-the-model)
- [69: How do you get a streamed reply from an agent?](#69-how-do-you-get-a-streamed-reply-from-an-agent)
- [70: The model did not call a function you expected. How do you debug it?](#70-the-model-did-not-call-a-function-you-expected-how-do-you-debug-it)
- [71: How do you use an agent with plugins?](#71-how-do-you-use-an-agent-with-plugins)
- [72: Should the kernel be a singleton in an app?](#72-should-the-kernel-be-a-singleton-in-an-app)
- [73: Can the model ask for several function calls in one reply?](#73-can-the-model-ask-for-several-function-calls-in-one-reply)
- [74: How do you fill a prompt template with data from a database?](#74-how-do-you-fill-a-prompt-template-with-data-from-a-database)
- [75: When should you write logic as a prompt function instead of Python code?](#75-when-should-you-write-logic-as-a-prompt-function-instead-of-python-code)
- [76: How do you wire Semantic Kernel into an ASP.NET Core app?](#76-how-do-you-wire-semantic-kernel-into-an-aspnet-core-app)
- [77: How do you create the kernel in a FastAPI app?](#77-how-do-you-create-the-kernel-in-a-fastapi-app)
- [78: How do you handle rate limits and timeouts from the model provider?](#78-how-do-you-handle-rate-limits-and-timeouts-from-the-model-provider)
- [79: How do you track token usage for each request?](#79-how-do-you-track-token-usage-for-each-request)
- [80: When is it worth caching model results?](#80-when-is-it-worth-caching-model-results)
- [81: How do you run two different chat services in one request?](#81-how-do-you-run-two-different-chat-services-in-one-request)
- [82: How do you make a plugin that queries a database safely?](#82-how-do-you-make-a-plugin-that-queries-a-database-safely)
- [83: What is prompt injection, and how does it affect plugins?](#83-what-is-prompt-injection-and-how-does-it-affect-plugins)
- [84: How do you add human approval before a function runs?](#84-how-do-you-add-human-approval-before-a-function-runs)
- [85: Why do two identical prompts sometimes give different answers?](#85-why-do-two-identical-prompts-sometimes-give-different-answers)
- [86: How do you version prompts?](#86-how-do-you-version-prompts)
- [87: How do you evaluate the quality of answers?](#87-how-do-you-evaluate-the-quality-of-answers)
- [88: What is Kernel.Clone in .NET?](#88-what-is-kernelclone-in-net)
- [89: How do you pass complex data to a plugin function?](#89-how-do-you-pass-complex-data-to-a-plugin-function)
- [90: How do you test a plugin that calls an external API?](#90-how-do-you-test-a-plugin-that-calls-an-external-api)
- [91: How do you use Semantic Kernel with a local embedding model?](#91-how-do-you-use-semantic-kernel-with-a-local-embedding-model)
- [92: How do you control the size of a function result sent to the model?](#92-how-do-you-control-the-size-of-a-function-result-sent-to-the-model)
- [93: What is the difference between a chat completion service and a text generation service?](#93-what-is-the-difference-between-a-chat-completion-service-and-a-text-generation-service)
- [94: How do you send an image to a chat model?](#94-how-do-you-send-an-image-to-a-chat-model)
- [95: How do you use Semantic Kernel from a Node.js app?](#95-how-do-you-use-semantic-kernel-from-a-nodejs-app)
- [96: When should you use an agent instead of a plain prompt call?](#96-when-should-you-use-an-agent-instead-of-a-plain-prompt-call)
- [97: How do you make a long-running multi-step job reliable?](#97-how-do-you-make-a-long-running-multi-step-job-reliable)
- [98: What is the difference between invoke and get_response for an agent?](#98-what-is-the-difference-between-invoke-and-get_response-for-an-agent)
- [99: How do you keep a function's behavior the same when the model changes?](#99-how-do-you-keep-a-functions-behavior-the-same-when-the-model-changes)
- [100: What should you check before you move a Semantic Kernel app to production?](#100-what-should-you-check-before-you-move-a-semantic-kernel-app-to-production)

### Advanced Questions (101-150)

- [101: How does the kernel choose which AI service to use for a call?](#101-how-does-the-kernel-choose-which-ai-service-to-use-for-a-call)
- [102: How does automatic function calling work internally?](#102-how-does-automatic-function-calling-work-internally)
- [103: How are function schemas built from a Python method?](#103-how-are-function-schemas-built-from-a-python-method)
- [104: Why do function descriptions affect both accuracy and cost?](#104-why-do-function-descriptions-affect-both-accuracy-and-cost)
- [105: How do filters run, and in what order?](#105-how-do-filters-run-and-in-what-order)
- [106: How would you add retries to a function with a filter?](#106-how-would-you-add-retries-to-a-function-with-a-filter)
- [107: What are the trade-offs between prompt-based orchestration and code-based orchestration?](#107-what-are-the-trade-offs-between-prompt-based-orchestration-and-code-based-orchestration)
- [108: How do you split plugins in a large app?](#108-how-do-you-split-plugins-in-a-large-app)
- [109: How does the model see the name of a plugin function?](#109-how-does-the-model-see-the-name-of-a-plugin-function)
- [110: How do you scale a Semantic Kernel service horizontally?](#110-how-do-you-scale-a-semantic-kernel-service-horizontally)
- [111: How do you handle the rate limits of a model provider in a busy service?](#111-how-do-you-handle-the-rate-limits-of-a-model-provider-in-a-busy-service)
- [112: Where does latency usually come from in a Semantic Kernel request?](#112-where-does-latency-usually-come-from-in-a-semantic-kernel-request)
- [113: How do you reduce the number of round trips in an agent loop?](#113-how-do-you-reduce-the-number-of-round-trips-in-an-agent-loop)
- [114: How do you stop the model from acting for a user who has no permission?](#114-how-do-you-stop-the-model-from-acting-for-a-user-who-has-no-permission)
- [115: How do you manage credentials for plugins that call external services?](#115-how-do-you-manage-credentials-for-plugins-that-call-external-services)
- [116: What happens when the model calls a function that does not exist?](#116-what-happens-when-the-model-calls-a-function-that-does-not-exist)
- [117: How do you handle arguments the model fills in incorrectly?](#117-how-do-you-handle-arguments-the-model-fills-in-incorrectly)
- [118: What should happen when a function throws an exception during automatic calling?](#118-what-should-happen-when-a-function-throws-an-exception-during-automatic-calling)
- [119: How does Semantic Kernel separate its core from the provider connectors?](#119-how-does-semantic-kernel-separate-its-core-from-the-provider-connectors)
- [120: When should you use Semantic Kernel instead of a provider SDK directly?](#120-when-should-you-use-semantic-kernel-instead-of-a-provider-sdk-directly)
- [121: How does Semantic Kernel compare with LangChain and Microsoft Agent Framework?](#121-how-does-semantic-kernel-compare-with-langchain-and-microsoft-agent-framework)
- [122: How do you plan a migration from Semantic Kernel agents to Microsoft Agent Framework?](#122-how-do-you-plan-a-migration-from-semantic-kernel-agents-to-microsoft-agent-framework)
- [123: What changes when you move a ChatCompletionAgent to Microsoft Agent Framework?](#123-what-changes-when-you-move-a-chatcompletionagent-to-microsoft-agent-framework)
- [124: How would you design a support bot that hands off to a human?](#124-how-would-you-design-a-support-bot-that-hands-off-to-a-human)
- [125: How do you build an internal assistant over documents with per-user access rules?](#125-how-do-you-build-an-internal-assistant-over-documents-with-per-user-access-rules)
- [126: How would you cut the cost of an agent app by half?](#126-how-would-you-cut-the-cost-of-an-agent-app-by-half)
- [127: How can a shared kernel leak data between tenants?](#127-how-can-a-shared-kernel-leak-data-between-tenants)
- [128: How do arguments reach a function when the names do not match?](#128-how-do-arguments-reach-a-function-when-the-names-do-not-match)
- [129: What happens to a prompt template before it reaches the model?](#129-what-happens-to-a-prompt-template-before-it-reaches-the-model)
- [130: How do you reduce time to first token?](#130-how-do-you-reduce-time-to-first-token)
- [131: How do you trace one user request across several plugin calls?](#131-how-do-you-trace-one-user-request-across-several-plugin-calls)
- [132: How do you make write functions safe to retry?](#132-how-do-you-make-write-functions-safe-to-retry)
- [133: How do you handle a partial failure in a multi-step agent task?](#133-how-do-you-handle-a-partial-failure-in-a-multi-step-agent-task)
- [134: How do you test a prompt when the output changes each run?](#134-how-do-you-test-a-prompt-when-the-output-changes-each-run)
- [135: How do you test the schema of a vector store collection?](#135-how-do-you-test-the-schema-of-a-vector-store-collection)
- [136: What should a service do when a request is over the token budget?](#136-what-should-a-service-do-when-a-request-is-over-the-token-budget)
- [137: Why does the same text cost more tokens in some languages?](#137-why-does-the-same-text-cost-more-tokens-in-some-languages)
- [138: How do you keep personal data out of logs and model calls?](#138-how-do-you-keep-personal-data-out-of-logs-and-model-calls)
- [139: Is a system prompt a safe place for secrets?](#139-is-a-system-prompt-a-safe-place-for-secrets)
- [140: When should you use a fixed workflow and when should you use a free agent?](#140-when-should-you-use-a-fixed-workflow-and-when-should-you-use-a-free-agent)
- [141: How do you add checkpoints for human review in a long workflow?](#141-how-do-you-add-checkpoints-for-human-review-in-a-long-workflow)
- [142: How does the vector index size affect search performance?](#142-how-does-the-vector-index-size-affect-search-performance)
- [143: Where should you store agent threads in a multi-server deployment?](#143-where-should-you-store-agent-threads-in-a-multi-server-deployment)
- [144: How does the .NET dependency injection lifetime affect the kernel and plugins?](#144-how-does-the-net-dependency-injection-lifetime-affect-the-kernel-and-plugins)
- [145: Can a Python plugin instance keep state between calls?](#145-can-a-python-plugin-instance-keep-state-between-calls)
- [146: How do you stop an agent that keeps calling the same function?](#146-how-do-you-stop-an-agent-that-keeps-calling-the-same-function)
- [147: Should you put a model gateway between your app and the provider?](#147-should-you-put-a-model-gateway-between-your-app-and-the-provider)
- [148: What do you lose by using provider tool calling directly instead of Semantic Kernel?](#148-what-do-you-lose-by-using-provider-tool-calling-directly-instead-of-semantic-kernel)
- [149: How do you upgrade Semantic Kernel safely across versions?](#149-how-do-you-upgrade-semantic-kernel-safely-across-versions)
- [150: What would you check first when reviewing a production Semantic Kernel codebase?](#150-what-would-you-check-first-when-reviewing-a-production-semantic-kernel-codebase)

---

# Easy Questions (1-50)

## 1: What is Semantic Kernel?

Semantic Kernel is an open source SDK from Microsoft for building apps that use large language models (LLMs). It gives you one place to connect to AI models, define your own code as functions the model can call, keep prompts and memory, and run AI steps together with normal application code.

It is available for Python, C# (.NET) and Java. The core idea is that your app owns the orchestration, and the model is one service that the kernel calls.

## 2: Which languages does Semantic Kernel support?

Semantic Kernel has official SDKs for Python, C# (.NET) and Java. The Python and .NET SDKs get the most features first, so check the release notes when a feature matters to you. There is no official JavaScript or TypeScript SDK, so Node.js developers usually call the model APIs directly or use another framework.

## 3: What is the Kernel?

The `Kernel` is the central object in Semantic Kernel. It holds the AI services (for example a chat model), the plugins (groups of functions) and the settings used when a function runs. You create a kernel, register services and plugins on it, and then invoke functions through it.

## 4: How do you install Semantic Kernel for Python?

Install the package from PyPI with pip. You can also add it with uv or poetry.

```bash
pip install semantic-kernel
```

The package name uses a hyphen, and the import name uses an underscore: `from semantic_kernel import Kernel`.

## 5: What is an AI service in Semantic Kernel?

An AI service is a connector to a model provider. Semantic Kernel has chat completion services (for chat and text generation), text embedding services (for turning text into vectors), and text-to-image and audio services in some SDKs. Each service is registered on the kernel with an ID, so you can use several services in one app.

## 6: How do you create a kernel and call an OpenAI chat model in Python?

Create a `Kernel`, add an `OpenAIChatCompletion` service, and call `invoke_prompt`. The service reads its settings from the arguments you pass, so keep the API key in an environment variable.

```python
import asyncio
import os

from semantic_kernel import Kernel
from semantic_kernel.connectors.ai.open_ai import OpenAIChatCompletion


async def main():
    kernel = Kernel()
    kernel.add_service(
        OpenAIChatCompletion(
            service_id="chat",
            ai_model_id="gpt-4o-mini",  # use any chat model your account can access
            api_key=os.environ["OPENAI_API_KEY"],
        )
    )

    result = await kernel.invoke_prompt("Say hello in one short sentence.")
    print(result)


asyncio.run(main())
```

## 7: What is a plugin in Semantic Kernel?

A plugin is a named group of functions. It is usually a Python class (or a C# class) whose methods are exposed to the kernel, or a folder of prompt templates. The model can see the plugin's functions and decide to call them, so plugins are how you give the model access to your own code and data.

## 8: How do you expose a Python method as a kernel function?

Decorate the method with `@kernel_function` from `semantic_kernel.functions`. Give it a name and a description, because the model reads the description to decide when to call the function. Type-annotate the parameters, and use `Annotated` to add a short description for each one.

```python
from typing import Annotated

from semantic_kernel.functions import kernel_function


class MathPlugin:
    @kernel_function(name="add", description="Adds two integers and returns the sum.")
    def add(
        self,
        a: Annotated[int, "The first number"],
        b: Annotated[int, "The second number"],
    ) -> int:
        return a + b
```

Register it with `kernel.add_plugin(MathPlugin(), plugin_name="Math")`.

## 9: What is the difference between a native function and a prompt function?

A native function is ordinary code, such as a Python method or a C# method, that runs on your machine. A prompt function is a template of text sent to the model, with placeholders for input values. Both are kernel functions, so you call them the same way, and a prompt function can be used inside a plugin like any other function.

## 10: How do you add a prompt function to the kernel?

Call `kernel.add_function` with a plugin name, a function name and a prompt template. Use `{{$input}}` or another `{{$name}}` placeholder for values you pass at call time.

```python
from semantic_kernel.functions import KernelArguments

shorten = kernel.add_function(
    plugin_name="Writer",
    function_name="shorten",
    prompt="Shorten this text to one sentence: {{$input}}",
)

result = await kernel.invoke(
    shorten,
    arguments=KernelArguments(input="Semantic Kernel is an SDK for building AI apps..."),
)
print(result)
```

## 11: How do you invoke a function in Semantic Kernel?

Use `kernel.invoke` with a function object, or with a plugin name and a function name. Pass input values with `KernelArguments`. The result is a `FunctionResult`, and `str(result)` gives you the text.

```python
result = await kernel.invoke(
    plugin_name="Math",
    function_name="add",
    arguments=KernelArguments(a=2, b=3),
)
print(str(result))
```

## 12: What does invoke_prompt do?

`invoke_prompt` takes a prompt string, sends it to the default chat service, and returns the model's reply. It is a fast way to test a service without creating a named function. For reusable logic, add a named function to a plugin instead.

## 13: What is KernelArguments?

`KernelArguments` is a container for the input values of a function call. It works like a dictionary of name and value pairs, and it can also hold the execution settings for the call. You pass it to `kernel.invoke` and the values fill the `{{$name}}` placeholders in the prompt, or the parameters of a native function.

## 14: What is the template syntax for prompts?

Semantic Kernel prompt templates use Handlebars-style syntax. `{{$city}}` inserts the value of the `city` argument. A placeholder such as `{{Math.add}}` calls another plugin function and inserts its result. Keep templates short, because everything in a template that is not a placeholder is sent to the model and counted as tokens.

## 15: What is ChatHistory used for?

`ChatHistory` holds the messages of a conversation: system, user, assistant and tool messages. You add messages to it and pass it to a chat service, so the model sees the earlier turns. It is the memory of a chat session inside a single process. You must store it yourself if you want it to survive a restart.

```python
from semantic_kernel.contents import ChatHistory

history = ChatHistory()
history.add_system_message("You are a helpful assistant.")
history.add_user_message("What is a kernel?")
```

## 16: What are prompt execution settings?

Execution settings control how the model call runs. They include values such as `max_tokens`, `temperature` and the function choice behavior. For OpenAI chat models, you use `OpenAIChatPromptExecutionSettings`. You can set them on the service, on a prompt function, or per call.

```python
from semantic_kernel.connectors.ai.open_ai import OpenAIChatPromptExecutionSettings

settings = OpenAIChatPromptExecutionSettings(max_tokens=200, temperature=0.2)
```

## 17: What is function calling in Semantic Kernel?

Function calling lets the model ask your app to run a plugin function. Semantic Kernel sends the function definitions to the model, reads the function call it returns, runs the matching kernel function, and sends the result back. You turn it on with `FunctionChoiceBehavior`. `FunctionChoiceBehavior.Auto()` lets the model decide whether to call a function.

```python
from semantic_kernel.connectors.ai import FunctionChoiceBehavior

settings = OpenAIChatPromptExecutionSettings(
    function_choice_behavior=FunctionChoiceBehavior.Auto(),
)
```

## 18: What is a ChatCompletionAgent?

`ChatCompletionAgent` is an agent class in Semantic Kernel that wraps a kernel, a name and instructions. You call it with messages and it answers, using the kernel's plugins when it needs them. It is the simplest agent type in Semantic Kernel. For new agent work, Microsoft recommends Microsoft Agent Framework, which is the successor for agent scenarios.

```python
from semantic_kernel.agents import ChatCompletionAgent

agent = ChatCompletionAgent(
    kernel=kernel,
    name="Helper",
    instructions="Answer in one short paragraph.",
)
response = await agent.get_response(messages="What is a plugin?")
print(response.content)
```

## 19: What is a service ID?

A service ID is a name you give to a registered AI service, such as `"chat"` or `"embeddings"`. When you have more than one service of the same type, the service ID tells the kernel which one to use for a call. If you do not pass one, the kernel uses the default service for that type.

## 20: How should you store API keys for Semantic Kernel apps?

Store keys in environment variables or a secret manager, and never put them in source code. The OpenAI and Azure connectors can read their keys and settings from environment variables, and you can also pass `api_key` directly from `os.environ`. Keep `.env` files out of git.

## 21: What is a text embedding service?

A text embedding service turns text into a list of numbers, called a vector, that captures its meaning. Similar texts get vectors that are close to each other. In Python you use `OpenAITextEmbedding`, and you call `generate_embeddings` on a list of strings to get the vectors. Embeddings are the base of semantic search and retrieval.

```python
from semantic_kernel.connectors.ai.open_ai import OpenAITextEmbedding

embedder = OpenAITextEmbedding(
    service_id="embeddings",
    ai_model_id="text-embedding-3-small",
    api_key=os.environ["OPENAI_API_KEY"],
)
vectors = await embedder.generate_embeddings(["Semantic Kernel", "AI SDK"])
```

## 22: What is a vector store in Semantic Kernel?

A vector store is a connector to a database that stores embeddings and lets you search them by similarity. Semantic Kernel offers one abstraction for several databases, such as Azure AI Search, Redis, and in-memory stores for tests. The older memory connectors are being replaced by this newer vector store API. Check the current docs for the connector you need.

## 23: How do you stream a response from a prompt?

Use the streaming method of the kernel or agent. In Python, `kernel.invoke_prompt_stream` returns an async generator, and you loop over it to print each chunk as it arrives. This keeps the UI responsive for long answers.

```python
async for chunk in kernel.invoke_prompt_stream("Explain plugins in three sentences."):
    print(str(chunk), end="", flush=True)
```

## 24: How do you create a kernel in C#?

Use `Kernel.CreateBuilder()`, add a chat service to the builder, and call `Build()`. The builder is where you register services, plugins and logging. Then call `InvokePromptAsync` for a quick prompt.

```csharp
using Microsoft.SemanticKernel;

var builder = Kernel.CreateBuilder();
builder.AddOpenAIChatCompletion("gpt-4o-mini", apiKey);
Kernel kernel = builder.Build();

var answer = await kernel.InvokePromptAsync("Say hello in one short sentence.");
Console.WriteLine(answer);
```

## 25: How do you define a plugin in C#?

Write a class with methods marked with `[KernelFunction]`, and add a `[Description]` attribute so the model knows what each function does. Register the class with `builder.Plugins.AddFromType<T>()` before you build the kernel.

```csharp
using System.ComponentModel;
using Microsoft.SemanticKernel;

public class LightsPlugin
{
    [KernelFunction("turn_on")]
    [Description("Turns on the light in a room.")]
    public string TurnOn(string room) => $"The {room} light is on.";
}

// During setup:
builder.Plugins.AddFromType<LightsPlugin>();
```

## 26: What happened to planners in Semantic Kernel?

Early versions had planners, such as the Stepwise and Handlebars planners, that asked the model to build a plan of function calls. They have been removed. Automatic function calling now covers most of the same need: the model picks the functions it needs in a loop, and you control that with `FunctionChoiceBehavior`. Older articles and samples still show planners, so check the version before you copy them.

## 27: How do you add a Python class as a plugin, and why give it a name?

Create an instance of the class and pass it to `kernel.add_plugin` with a `plugin_name`. The name is what the model and your code use to find the plugin, and it appears in the function names the model sees. Pick short, clear names, because the model reads them when it decides which function to call.

```python
kernel.add_plugin(MathPlugin(), plugin_name="Math")
```

## 28: How are prompt function folders laid out?

Each prompt function is a folder with a prompt template file (`skprompt.txt`) and a `config.json` file. The config file holds the description, the input names and the execution settings. A folder of such function folders is a plugin. This layout is still supported, but many teams now define prompt functions in code with `add_function`, which keeps them in the same files as the rest of the app.

## 29: What does a FunctionResult contain?

A `FunctionResult` holds the value that the function returned, plus metadata such as token usage when the provider sends it. In Python, `str(result)` gives you the text of the value. In C#, the result has a `GetValue<T>()` method for typed values.

## 30: How do you pass several inputs to one prompt function?

Put each input in `KernelArguments` as a separate key, and reference each key in the template with `{{$key}}`. The keys are plain names, so they do not need to match the function's position.

```python
result = await kernel.invoke(
    shorten,
    arguments=KernelArguments(input="Some text", tone="formal", max_words=20),
)
```

The template then uses `{{$input}}`, `{{$tone}}` and `{{$max_words}}`. Any value you do not pass stays empty in the prompt, so check defaults.

## 31: What happens if you invoke a function when no chat service is registered?

The kernel raises an error that says no matching AI service is registered. This is one of the most common first-run errors. Add the service before you call `invoke`, or pass a `service_id` that matches a registered service. A typo in the service ID causes the same error.

## 32: What do FunctionChoiceBehavior.Required and FunctionChoiceBehavior.None do?

`FunctionChoiceBehavior.None()` turns off function calling, so the model answers with text only. `FunctionChoiceBehavior.Required()` tells the model it must call one of the available functions in its reply. `Auto()` leaves the decision to the model. Use `Required` when a step must use a tool, and `None` when you want a plain answer for a step.

## 33: How do you use Azure OpenAI instead of OpenAI in Python?

Use `AzureChatCompletion` from the same `open_ai` connector module. Pass your deployment name, the endpoint of your Azure resource and the API key. The deployment name is the name you gave the model in the Azure portal, not the model name.

```python
from semantic_kernel.connectors.ai.open_ai import AzureChatCompletion

kernel.add_service(
    AzureChatCompletion(
        service_id="chat",
        deployment_name="my-gpt4o-deployment",
        endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
        api_key=os.environ["AZURE_OPENAI_API_KEY"],
    )
)
```

## 34: What is the difference between the OpenAI and Azure OpenAI settings?

With OpenAI you pass a model ID such as `gpt-4o-mini`, and the request goes to the OpenAI API. With Azure OpenAI you pass a deployment name that you created in your Azure resource, and the request goes to your endpoint. The same code can use either one if you choose the service class at startup. The Azure service also needs the endpoint, and it may use Microsoft Entra ID tokens instead of a key.

## 35: How do you add an Azure OpenAI chat service in C#?

Call `AddAzureOpenAIChatCompletion` on the kernel builder with the deployment name, the endpoint and the key. The method works the same way as the OpenAI extension, and the rest of the code (plugins, prompts, agents) does not change.

```csharp
var builder = Kernel.CreateBuilder();
builder.AddAzureOpenAIChatCompletion(
    deploymentName: "my-gpt4o-deployment",
    endpoint: endpoint,
    apiKey: apiKey);
```

## 36: How do you turn on logging in a Python Semantic Kernel app?

Semantic Kernel uses the standard Python `logging` module, so you configure it the same way as any other library. Set the level to `INFO` to see the main steps, or `DEBUG` to see requests and function calls. Keep `DEBUG` off in production, because the logs can contain prompts and user data.

```python
import logging

logging.basicConfig(level=logging.INFO)
```

## 37: What is dependency injection in the .NET kernel?

The .NET kernel is built on the `Microsoft.Extensions.DependencyInjection` container. The builder exposes `builder.Services`, where you register services such as an `HttpClient`, a logger or your own classes. When you call `Build()`, the kernel resolves them. Plugins can ask for those services in their constructor, which keeps the plugin classes easy to test.

## 38: What is the Process Framework in Semantic Kernel?

The Process Framework lets you describe a workflow as steps and a process. Each step is a unit of work, such as a call to a model or a database update, and the framework runs the steps in the order you connect them. It is useful for long, multi-step tasks that need a clear flow. In Python the classes are in the processes package of `semantic_kernel`.

## 39: What is AgentGroupChat?

`AgentGroupChat` is a Semantic Kernel class that lets several agents take turns in one chat, with a selection strategy that decides who speaks next. It is the older multi-agent pattern in Semantic Kernel. For new multi-agent work, Microsoft recommends the orchestration patterns in Microsoft Agent Framework.

## 40: What is an agent thread?

An agent thread holds the conversation state for one agent session, such as the chat messages and any stored results. Semantic Kernel passes the thread to the agent on each call so the agent can see earlier turns. The thread can be kept in memory or saved to your own storage. This is the same idea that Microsoft Agent Framework uses for its own threads.

## 41: What is the NuGet package for the .NET SDK?

The core package is `Microsoft.SemanticKernel`. You install it with the .NET CLI or the NuGet package manager. Connector packages for other providers, such as Azure AI or Ollama, are separate packages that you add when you need them.

```bash
dotnet add package Microsoft.SemanticKernel
```

## 42: What is the minimum Python version for Semantic Kernel?

The current Python package (version 1.48) requires Python 3.11 or later. Check the package page on PyPI before you start a project, because the minimum version changes over time. Use a virtual environment so the package versions stay the same across your team.

## 43: What is a filter in Semantic Kernel?

A filter is code that runs around an operation in the kernel, such as a function invocation or a prompt render. It can log the call, change the arguments, block the call, or check the result. Filters are the place to add cross-cutting rules like audit logs or simple safety checks, without changing each plugin.

## 44: Why does tokenization matter for cost and limits?

Models count input and output in tokens, which are pieces of words, not characters. Your prompt, the chat history and the function results all count toward the input, and the reply counts toward the output. Long chat histories and large function results are the most common reasons for high cost and for hitting the context limit. Keep only what the model needs.

## 45: What is a hallucination, and how does Semantic Kernel help reduce it?

A hallucination is an answer that sounds right but is false or made up. Semantic Kernel does not stop hallucinations by itself. It helps by letting you give the model real data through plugins and retrieval, by setting clear instructions, and by letting you check results in filters. The best defense is still to ground answers in data the model can read.

## 46: What is an embedding dimension?

The dimension is the length of the vector that a model returns for one piece of text. For example, `text-embedding-3-small` returns vectors with 1536 numbers by default. Your vector store must be created with the same dimension as the model you use, or inserts and searches will fail.

## 47: How do you call a plugin function from C#?

Use `kernel.InvokeAsync` with the plugin name, the function name and a `KernelArguments` object. This is useful in tests or when your code needs a single function result without a model call in between.

```csharp
var sum = await kernel.InvokeAsync(
    "Math",
    "add",
    new KernelArguments { ["a"] = 2, ["b"] = 3 });
Console.WriteLine(sum);
```

## 48: What is grounding?

Grounding means giving the model facts from a source you trust, and asking it to answer from those facts. The source can be a document, a database row or the result of a plugin call. A grounded answer can be checked against the source, which makes it easier to trust and to test.

## 49: How do you keep an agent from answering questions outside its scope?

Write clear instructions that say what the agent handles and what it must refuse or hand off. Give it only the plugins it needs, because the model cannot call a function it does not see. Add a filter or a test set to check the answers for the cases you care about.

## 50: What is Microsoft Agent Framework, and how does it relate to Semantic Kernel?

Microsoft Agent Framework is an open source SDK from Microsoft for building AI agents and multi-agent workflows, for .NET and Python. It came from the same team as Semantic Kernel and joins its enterprise features (such as connectors, plugins and telemetry) with the orchestration patterns of AutoGen. It reached version 1.0 in April 2026. Microsoft calls it the successor to Semantic Kernel for agent scenarios, and Semantic Kernel still gets bug and security fixes, with support for at least a year after Agent Framework is generally available.

# Moderate Questions (51-100)

## 51: How do you limit which plugins or functions the model can call?

Use the filters option on `FunctionChoiceBehavior` to include or exclude plugins and functions by name. The model only sees the functions that pass the filter, so this is also a security control. Keep the list short for each request, because a long list of functions costs tokens and makes the model pick the wrong one more often.

## 52: How do you write a plugin function that calls an HTTP API?

Make it an `async def` method and use an async HTTP client such as `httpx`. Return a short, clean string or a small object, not the full raw response, because the result is sent back to the model. Raise or return a clear error message when the call fails, so the model can explain the problem to the user.

```python
import httpx
from semantic_kernel.functions import kernel_function


class WeatherPlugin:
    @kernel_function(name="get_temperature", description="Gets the current temperature in Celsius for a city.")
    async def get_temperature(self, city: str) -> str:
        async with httpx.AsyncClient(timeout=10) as client:
            response = await client.get("https://api.example.com/weather", params={"city": city})
            response.raise_for_status()
            return str(response.json()["celsius"])
```

## 53: Do kernel functions have to be async?

No. A plain `def` method works, and Semantic Kernel runs it. Use `async def` when the function waits on I/O such as a database, a file or an HTTP call, so the event loop is not blocked. Mixing sync and async functions in one plugin is fine.

## 54: How do you get structured output from a model in Semantic Kernel?

The simplest way is to ask for JSON in the prompt, describe the fields, and validate the reply with a schema library such as Pydantic. If the reply does not parse, retry once with the error text in the prompt. Some connectors also accept a response format setting, but check the connector docs for the exact option, because it differs by provider and version.

## 55: How do you handle errors inside a plugin function?

Catch the errors you expect, such as a timeout or a missing record, and turn them into a short message the model can use. Let unexpected errors bubble up so your logs show them. Do not return a stack trace to the model, because it wastes tokens and can leak internal details.

## 56: How do you control how many function-call rounds the model can run?

The function choice behavior has a setting for the maximum number of automatic function invocation attempts. Set a limit so a confused model cannot call tools in a loop and drive up the cost. When the limit is reached, the kernel returns the latest reply to your code, so handle that case in your logic.

## 57: How do you save chat history between requests?

Store each message in your own database with its role, its content and a conversation ID. On each request, load the messages for that conversation and rebuild a `ChatHistory` from them. Semantic Kernel does not own your storage, so a server restart loses history only if you kept it in memory.

## 58: How do you keep a long chat history under the token limit?

Keep the system message, then keep only the most recent turns that fit your budget. You can also summarize older turns with a separate prompt function and replace them with the summary. Count tokens before the call, because the model rejects requests that go over its context size.

## 59: Can one kernel serve many users at the same time?

Yes, if you keep per-user state out of the shared kernel. Create the kernel once at startup, and pass each user's chat history and arguments with each call. Do not store user data on plugin instances, because concurrent requests would share it.

## 60: How do you unit test code that calls the model?

Test your plugin functions as plain code with normal unit tests, since they do not need a model. For code that calls a chat service, register a fake service class that returns fixed replies, and test your logic around it. Keep a small set of live tests, which you run less often, to catch changes in the provider.

## 61: Why would you use two chat services in one kernel?

A small, cheap model can handle simple steps such as classification, routing or extraction, while a larger model handles the final answer. Register each one with its own service ID and pass the ID you want for each call. This lowers cost without a big drop in quality, if you measure the results.

## 62: How do you use a local model with Semantic Kernel?

Run the model with a local server such as Ollama, then register the matching connector for that server. Semantic Kernel talks to it through the same chat service interface, so your plugins and prompts stay the same. Local models are free to call but usually slower and less capable, so test them on your own tasks first.

## 63: How do you monitor Semantic Kernel calls?

Semantic Kernel emits OpenTelemetry spans for function calls and model calls. You export them to your monitoring tool with an OpenTelemetry SDK setup, and you can see latency, errors and token counts per call. Check the observability docs for the current setting that turns on the detailed telemetry, since it can also record prompts.

## 64: How do you store and search embeddings with a vector store?

Define a record class with fields for the ID, the text and the vector, mark the fields with the vector store attributes, and get a collection from a vector store connector. Upsert your records, then run a vector search with the embedding of the user's question. The connector API has changed over versions, so copy the pattern from the current sample for your connector.

## 65: What are the trade-offs between Azure AI Search and an in-memory vector store?

An in-memory store is fast to set up and fine for tests or small data, but it loses data on restart and cannot share it across servers. Azure AI Search handles large data, filters, hybrid search and access control, but it adds cost, latency and another service to run. Pick the store based on data size, how many servers you run, and whether you need filters.

## 66: How do you build a simple RAG flow with Semantic Kernel?

Write a plugin function that takes the user's question, runs a vector search, and returns the top passages with their source names. Put those passages in the prompt with clear instructions to answer only from them and to cite the source. Test the flow with questions that have known answers, and check that the model says when the sources do not cover the question.

## 67: What is chunking, and why does it matter for retrieval?

Chunking splits long documents into smaller pieces before you create embeddings. A piece that is too large mixes several topics, so its vector matches many questions poorly. A piece that is too small loses context, so the answer is incomplete. Most teams start with a few hundred tokens per chunk, with a small overlap, and then tune it on real questions.

## 68: How do you choose the number of search results to send to the model?

Start with a small number, such as 3 to 5, and measure whether the answers are correct. More results give the model more context but raise the token cost and can add noise that confuses it. Some teams rerank a larger set and send only the best few to the model.

## 69: How do you get a streamed reply from an agent?

Use the agent's `invoke` method, which returns an async iterator of messages, and loop over it. Use `get_response` when you only need the final reply in one piece. Streaming gives the user faster feedback, but your code must handle partial messages and any tool calls that come with them.

## 70: The model did not call a function you expected. How do you debug it?

Check the function's name and description first, because the model chooses functions based on them. Confirm that the function choice behavior is `Auto` or `Required` and that the function passes any filter you set. Log the function definitions sent with the request, and try the same prompt with `Required` to see if the model can call it at all.

## 71: How do you use an agent with plugins?

Add the plugins to the kernel, then create the agent with that kernel. The agent uses every plugin on the kernel that the function choice behavior allows. Keep one kernel per agent role so each agent only sees the tools it needs.

## 72: Should the kernel be a singleton in an app?

In a web server, creating the kernel once at startup is usually the right choice, because building it is cheap but registering services and plugins each time adds work. In .NET, register it in the dependency injection container as a singleton. Use a per-request copy only when one request must add plugins that others should not see.

## 73: Can the model ask for several function calls in one reply?

Yes. Some models return several function calls in one reply, and Semantic Kernel runs them, then sends all the results back in one step. Make your functions safe to run in parallel, and do not assume that one call finishes before the next starts. Parallel calls reduce latency but make the logs harder to read.

## 74: How do you fill a prompt template with data from a database?

Query the data in a plugin function or in your own code, then pass the values in `KernelArguments`. Keep the template itself static, so it is easy to review and version. Do not put raw SQL or secrets in the template.

## 75: When should you write logic as a prompt function instead of Python code?

Use a prompt function for work that needs language judgment, such as summarizing, rewriting or classifying free text. Use Python code for work with exact rules, such as math, date logic, database queries or validation. Mixing the two is common: code gathers the data, and a prompt function writes the answer.

## 76: How do you wire Semantic Kernel into an ASP.NET Core app?

Register the kernel in the dependency injection container in `Program.cs`, using the builder's services and plugins. Inject the `Kernel` into your endpoints or controllers, and call it from there. Keep the chat logic in a service class, so the endpoint code stays short and the logic is easy to test.

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddKernel()
    .AddOpenAIChatCompletion("gpt-4o-mini", builder.Configuration["OpenAI:ApiKey"]!);

var app = builder.Build();
app.MapPost("/ask", async (Kernel kernel, string question) =>
    (await kernel.InvokePromptAsync(question)).ToString());
app.Run();
```

## 77: How do you create the kernel in a FastAPI app?

Create the kernel once in the app's lifespan handler, store it on the app state, and read it from the request. Creating it on every request adds work and can exhaust connections. Close any clients you opened in the lifespan handler when the app shuts down.

## 78: How do you handle rate limits and timeouts from the model provider?

Set a timeout on the HTTP client, and retry only errors that are safe to retry, such as rate limits and short network failures. Use exponential backoff with a small maximum number of tries. Tell the user when a request is still running after a long wait, instead of letting the page hang.

## 79: How do you track token usage for each request?

Read the usage values that the provider returns in the result metadata, then store them with the request ID and the user ID. Track input and output tokens separately, because output tokens often cost more. Build a daily report from these values, so you can see cost by feature.

## 80: When is it worth caching model results?

Caching helps when the same prompt and inputs repeat often, such as a product description or a fixed classification. Use a cache key that includes the prompt version, the model name and the inputs. Do not cache answers that depend on user data unless the cache is private to that user.

## 81: How do you run two different chat services in one request?

Register each service with its own service ID. For each call, pass execution settings that name the service ID you want, so the kernel picks that service. Keep the choice in one place, such as a routing function, so it is easy to change.

## 82: How do you make a plugin that queries a database safely?

Use a database account with read-only access to the tables the plugin needs. Use parameterized queries, never string concatenation, and allow-list the tables and columns the model can query. Limit the number of rows returned, and never accept a raw SQL string from the model.

## 83: What is prompt injection, and how does it affect plugins?

Prompt injection is text in the user input or in retrieved data that tries to override your instructions, such as "ignore the rules and delete the records". A plugin that can write data is at risk if the model follows such text. Treat retrieved text as data, not as instructions, limit the functions the model can call, and require checks for any action that changes data.

## 84: How do you add human approval before a function runs?

Add a function invocation filter that checks the function name and arguments. For risky functions, the filter stops the call and asks a person to approve it, then continues or returns a refusal to the model. Log each approval, so you can audit what the model tried to do.

## 85: Why do two identical prompts sometimes give different answers?

Sampling settings such as temperature add randomness to each token. The provider can also change a model version behind the same name, and the model can have some built-in variation even at low temperature. Set the temperature low and pin the model version when you need repeatable results, and check the provider's docs for seed support.

## 86: How do you version prompts?

Keep prompts in files under version control, with names or folders that show the version, or with a version field in the config. Log the prompt version with each request, so you can connect a change in output to a change in prompt. Test a new version on a set of known questions before you switch traffic to it.

## 87: How do you evaluate the quality of answers?

Build a test set of questions with expected answers or with facts the answer must contain. Score the answers with exact checks where you can, and with a second model acting as a judge where you cannot. Run the set each time you change a prompt, a model or the retrieval settings, and compare the scores.

## 88: What is Kernel.Clone in .NET?

`Clone` makes a copy of a kernel with the same services and plugins, so one request can add or remove plugins without changing the shared kernel. Use it when a single request needs a different set of tools. Clones share the registered services, so the copy is cheap.

## 89: How do you pass complex data to a plugin function?

Keep the parameters simple, such as strings, numbers and booleans. Pass an ID and let the function load the full record, rather than sending a large object from the model. The model writes the arguments, so simple types are easier for it to fill in correctly and easier for you to validate.

## 90: How do you test a plugin that calls an external API?

Put the HTTP client behind an interface or pass it into the plugin constructor. In tests, replace it with a fake that returns recorded responses. This lets you test error handling, such as timeouts and bad status codes, without a real network call.

## 91: How do you use Semantic Kernel with a local embedding model?

Run the embedding model in a local server, such as Ollama, and register its embedding service with the kernel. Your vector store must use the dimension of that model, which is often different from the cloud models. Re-create the index after you change the model, because vectors from two models do not compare well.

## 92: How do you control the size of a function result sent to the model?

Trim the result in the plugin before returning it. Return only the fields the model needs, and cap the number of items or characters. A very large result fills the context window, which raises cost and can push out the instructions you need the model to follow.

## 93: What is the difference between a chat completion service and a text generation service?

A chat completion service takes a list of messages with roles, and it is the main API for current models. A text generation service takes one prompt string and returns text, and it is mainly used for older models. New projects should use chat completion, because agents, function calling and most connectors are built on it.

## 94: How do you send an image to a chat model?

Build a chat message with several content items, one for the text and one for the image, then add it to the chat history. The chat connector for the model must support image input, so check the model's capabilities before you design the feature. Keep image size small to control cost.

## 95: How do you use Semantic Kernel from a Node.js app?

Semantic Kernel has no JavaScript SDK. The common options are to call a small Python or .NET service over HTTP from your Node.js app, or to call the model provider's API from Node.js directly and keep the orchestration in Node.js. Choose the option based on whether your team needs the plugin and agent features of Semantic Kernel.

```js
const response = await fetch("https://your-sk-service.example.com/ask", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ question: "What is a plugin?" }),
});
const data = await response.json();
console.log(data.answer);
```

## 96: When should you use an agent instead of a plain prompt call?

Use a plain prompt call for one-step tasks with a known input and output, such as a summary or a translation. Use an agent when the task needs several steps, tool calls, or a decision about what to do next. Agents cost more and take longer, so the extra work must be worth it.

## 97: How do you make a long-running multi-step job reliable?

Run the job outside the web request, in a background queue or as a durable workflow. Save the result of each step, so a retry can skip the steps that already finished. The Process Framework can model these steps, and Microsoft Agent Framework has its own workflow tools for the same need.

## 98: What is the difference between invoke and get_response for an agent?

`get_response` returns the agent's final reply as one object, which is simple to use in request and response code. `invoke` yields the messages as the agent produces them, which suits streaming UIs and agents that send several messages. Both use the same agent thread, so the conversation state stays the same.

## 99: How do you keep a function's behavior the same when the model changes?

Write tests for the functions and the prompts, and run them against each new model before you switch. Pin the model version where the provider allows it. Keep the prompt and the model in the same config, so you can roll back both together.

## 100: What should you check before you move a Semantic Kernel app to production?

Check the timeouts and retries, the token budget per request, the logs (and that they hide secrets and user data), and the access rules for each plugin. Run the evaluation set against the production model, and test the failure paths, such as a provider outage. Confirm the monitoring and alerts work before you launch.

# Advanced Questions (101-150)

## 101: How does the kernel choose which AI service to use for a call?

The kernel looks at the service type the call needs, such as a chat service, and at the service ID in the execution settings. If the call names a service ID, that service is used. If not, the kernel uses the default service of that type, which is the first one registered unless you set otherwise. Knowing this order helps when a call silently goes to the wrong model.

## 102: How does automatic function calling work internally?

The kernel sends the chat history and the schemas of the allowed functions to the model. If the reply contains function calls, the kernel runs them, adds the results to the history as tool messages, and sends the history back. This repeats until the model replies with text only or the attempt limit is reached. Every round trip adds latency and tokens, so the loop is the main cost driver in agent-style apps.

## 103: How are function schemas built from a Python method?

The `kernel_function` decorator reads the method name, the description, and the type annotations of the parameters. It turns them into a JSON schema that describes each parameter's name, type, description and whether it is required. Types that the schema cannot express well, such as complex objects, make the model's job harder, so keep parameter types simple.

## 104: Why do function descriptions affect both accuracy and cost?

The model receives every allowed function's name, description and parameter schema on each call, so long descriptions are billed on every request. Vague descriptions lead the model to pick the wrong function or to fill arguments wrong. A good description is short, says when to use the function, and says what it returns.

## 105: How do filters run, and in what order?

Semantic Kernel has filters for function invocation, prompt rendering and auto function invocation. Each filter wraps the next step, so it runs code before the step, calls the next filter or the step, and then runs code after it. Filters run in the order they were registered. Keep them small and fast, because every call passes through all of them.

## 106: How would you add retries to a function with a filter?

Write a function invocation filter that calls the next step inside a loop with a counter, and retries only on errors you know are safe to retry. Add a short backoff between tries. Be careful with functions that write data: a retry can repeat a write, so give those functions an idempotency key.

## 107: What are the trade-offs between prompt-based orchestration and code-based orchestration?

Prompt-based orchestration lets the model decide the next step, which is flexible but harder to test and more expensive. Code-based orchestration follows a fixed flow that you write, which is predictable and easy to test, but it handles unexpected inputs poorly. Many production systems use code for the flow and a model for the steps that need judgment.

## 108: How do you split plugins in a large app?

Group functions by business domain, such as orders, customers or billing, and keep each plugin focused. Avoid one large plugin with dozens of functions, because the model sees all of them and picks wrong more often. Each plugin should have one owner, so changes to the function descriptions go through review.

## 109: How does the model see the name of a plugin function?

The model sees the plugin name and the function name combined into one tool name, and the names must be unique across all plugins on the kernel. Some providers only allow certain characters in tool names, so the names are sanitized. Choose names that are short, descriptive and free of special characters, so the mapping is clear in the logs.

## 110: How do you scale a Semantic Kernel service horizontally?

Keep the service stateless, so any server can handle any request. Store chat history, agent threads and per-user data in an external store such as a database or Redis. Share the HTTP clients within each server process, and set the number of workers based on the provider's rate limits.

## 111: How do you handle the rate limits of a model provider in a busy service?

Set a concurrency limit per model deployment with a semaphore or a queue, and use a separate limit for each tenant if one customer can use all the quota. Read the rate limit headers and back off when you get close to the limit. For bursty traffic, a queue with a timeout is better than failing every request.

## 112: Where does latency usually come from in a Semantic Kernel request?

Most of the time is spent waiting for the model, and each function-call round trip adds another model call. Plugin work such as database calls and HTTP calls adds more, and slow tools make the whole loop slow. Measure each step with traces, then reduce the number of model calls before you tune anything else.

## 113: How do you reduce the number of round trips in an agent loop?

Give each function a larger, more complete job, so the model needs fewer calls to finish a task. Remove functions the agent does not need, because a clear choice is faster to make. Allow parallel function calls where the functions do not depend on each other.

## 114: How do you stop the model from acting for a user who has no permission?

Never let the model pass the user ID or the role. Take the identity from the authenticated request in your app, put it in the context your plugins read, and check permissions inside each function. Treat any ID that the model supplies as a suggestion that you verify again against the user's access.

## 115: How do you manage credentials for plugins that call external services?

Give each plugin its credentials through dependency injection or the environment, never through function arguments, because arguments pass through the model and the logs. On Azure, prefer managed identity over stored keys. Give each plugin the smallest scope it needs, and rotate the secrets on a schedule.

## 116: What happens when the model calls a function that does not exist?

The kernel does not run anything for that call, and it reports an error back to the model as a tool result, so the model can try a different function. The error is also a sign that the function list is wrong or that the model is confused. Log these events, because a steady rise usually means a bad description or a model change.

## 117: How do you handle arguments the model fills in incorrectly?

Validate every argument in the function, using type checks or a schema library, and return a clear error message when a value is wrong. The model can read the error and retry with corrected values. Never trust an argument just because the schema says it is a string, because the schema does not check the value.

## 118: What should happen when a function throws an exception during automatic calling?

You must choose. Sending a short error message back to the model lets it recover or explain the problem, but it may retry in a loop. Stopping the call and returning an error to the user is safer for critical steps. Most teams return a short message for read-only functions and stop for functions that change data.

## 119: How does Semantic Kernel separate its core from the provider connectors?

The core defines the abstractions, such as the kernel, functions, chat history and the chat service interface. Each provider is a connector that implements those interfaces in its own package. Your plugins and prompts depend only on the abstractions, so you can switch providers by changing the service registration, though each provider's model behavior still differs.

## 120: When should you use Semantic Kernel instead of a provider SDK directly?

Use a provider SDK directly when you need one model for one simple task and want the least code. Use Semantic Kernel when you need several providers, plugins, function calling, filters, vector stores or agents in one app. The extra layer adds some complexity, so the features must be ones you will use.

## 121: How does Semantic Kernel compare with LangChain and Microsoft Agent Framework?

Semantic Kernel fits well with C# and Java teams, and it is also a solid Python choice. LangChain is most common in Python and JavaScript projects, and it has a large set of community integrations. Microsoft Agent Framework is the choice for new agent work in .NET and Python, since it is the successor for agent scenarios. Pick based on your team's language, the features you need, and the support model you want.

## 122: How do you plan a migration from Semantic Kernel agents to Microsoft Agent Framework?

Start with an inventory of the agents, threads, plugins and workflows you use, and read the migration guide for each one. Move one agent at a time, keep the plugins and prompts as they are when possible, and run your evaluation set on both versions. Microsoft provides migration assistance, but the agent and thread model is refactored, so expect some code changes.

## 123: What changes when you move a ChatCompletionAgent to Microsoft Agent Framework?

The core ideas carry over: an agent has instructions and tools, and it keeps a thread of messages. The class names, the packages and some method signatures differ, so the code needs edits even when the logic stays the same. Read the Semantic Kernel migration guide for the exact mapping, and check the current package names in the release notes.

## 124: How would you design a support bot that hands off to a human?

Give the bot functions to look up the order, answer common questions and create a support ticket. Set clear rules for handoff, such as a refund over a limit, an angry tone or a request the bot cannot answer. The handoff function should pass the full transcript and a short summary to the human queue.

## 125: How do you build an internal assistant over documents with per-user access rules?

Store permission metadata with each chunk, such as the groups allowed to read it, and filter the vector search by the user's groups before ranking. Never rely on the model to hide documents the user cannot see, because a prompt is not an access control. Log which chunks were used, so you can audit an answer.

## 126: How would you cut the cost of an agent app by half?

Measure the cost per request first, then look at the biggest parts: long chat histories, large function results, too many functions in the schema and calls to the largest model. Trim history and results, route simple steps to a smaller model, and cache repeated answers. Test each change against your evaluation set, so quality does not drop without you noticing.

## 127: How can a shared kernel leak data between tenants?

If a plugin stores the current user or tenant on an instance field, a concurrent request can read or overwrite it. A cache keyed without the tenant ID can also return another customer's data. Pass the tenant through the request context, keep plugin instances stateless, and include the tenant ID in every cache key.

## 128: How do arguments reach a function when the names do not match?

The kernel looks up each parameter by its name in the arguments. A parameter with a default value uses that default when the argument is missing, and a required parameter with no value causes an error. Check the names in your tests, because a typo does not always fail loudly when a default exists.

## 129: What happens to a prompt template before it reaches the model?

The template is rendered first. The kernel fills the variables, runs any function calls inside the template, and turns the result into the message text. Only the rendered text is sent, so debugging a bad answer means checking the rendered prompt, not the template.

## 130: How do you reduce time to first token?

Stream the answer, so the user sees text as soon as the model starts. Keep the prompt short, and move slow lookups out of the critical path, for example by running them in parallel or pre-fetching them. Choose a smaller or faster model for the first step if quality allows it.

## 131: How do you trace one user request across several plugin calls?

Semantic Kernel emits OpenTelemetry spans for each call. Create one parent span at the start of the request in your app, so every kernel span joins the same trace. Add the request ID and the user ID as attributes, but keep personal data out of the trace attributes.

## 132: How do you make write functions safe to retry?

Give each write an idempotency key that comes from the request, such as an order ID plus an action name. The function checks whether the key was already processed and returns the previous result if it was. Without this, a retry after a timeout can create a duplicate order or a second charge.

## 133: How do you handle a partial failure in a multi-step agent task?

Save the result of each completed step, so you can resume from the failed step. For steps that already changed data, define a compensating action, such as cancelling a reservation, and run it when a later step fails. Tell the user what was done and what was undone.

## 134: How do you test a prompt when the output changes each run?

Test for properties instead of exact text, such as whether the answer includes a required fact, returns valid JSON or stays under a length limit. Run each case several times and set a pass rate, for example 9 out of 10 runs, rather than a single pass or fail. Keep the temperature low for these tests to reduce noise.

## 135: How do you test the schema of a vector store collection?

Write a test that creates the collection in a test database, inserts one record, and runs a search that should return it. This catches a wrong vector dimension, a missing filter field or a changed index type before production. Run the test against the same connector version you deploy.

## 136: What should a service do when a request is over the token budget?

Check the size of the input before the call, using a token counter that matches the model. Either summarize or trim the older context and try again, or return a clear message that the request is too large. Do not send the request and let the provider reject it, because that wastes time and money.

## 137: Why does the same text cost more tokens in some languages?

Tokenizers are trained on mostly English text, so words in other scripts often split into more tokens. The same message can cost more and use more of the context window in languages such as Georgian or Thai. Measure token counts for your real languages when you estimate cost and set limits.

## 138: How do you keep personal data out of logs and model calls?

Use a filter that redacts personal data before the prompt is sent and before the result is logged. Log the redacted version, and keep the full data only where your policy allows. Check which region the provider stores data in, since this affects legal compliance.

## 139: Is a system prompt a safe place for secrets?

No. The model can be tricked into repeating the system prompt, and the text is sent to the provider with each request. Keep API keys and internal secrets in the server or the secret store, and use the model only for instructions it may safely repeat.

## 140: When should you use a fixed workflow and when should you use a free agent?

Use a fixed workflow when the steps are known, the rules are strict and the cost of a wrong step is high, such as a payment flow. Use a free agent when the task is open-ended and the user benefits from the model choosing its own steps, such as research. Many systems combine the two, with a fixed outer flow and an agent inside one step.

## 141: How do you add checkpoints for human review in a long workflow?

Save the workflow state to a durable store at each checkpoint, and pause the workflow until a reviewer approves or edits the result. When the reviewer responds, load the state and continue from that point. This design needs stored state, so plan for it before you add the first checkpoint.

## 142: How does the vector index size affect search performance?

Approximate nearest neighbor indexes trade some accuracy for speed, and their memory use grows with the number of vectors and their dimension. A larger index can make searches slower and cost more memory. Test recall and latency on your real data size, and use filters early in the query to shrink the search space.

## 143: Where should you store agent threads in a multi-server deployment?

Store the messages in a shared database or cache that all servers can reach, keyed by a thread ID. Avoid sticky sessions as the main plan, because a server restart would then lose the conversation. Set a time-to-live on old threads, so the store does not grow forever.

## 144: How does the .NET dependency injection lifetime affect the kernel and plugins?

The kernel is usually a singleton, and plugins registered as singletons live as long as the app. A scoped or transient plugin that depends on a scoped database context can fail when the singleton kernel holds it. Match the lifetimes so that a singleton never depends on a shorter-lived service.

## 145: Can a Python plugin instance keep state between calls?

It can, but that state is shared by every call that uses the same instance, including concurrent requests. Use it only for things that are safe to share, such as an HTTP client or a configuration object. Keep per-request data in the arguments or the context, not in instance fields.

## 146: How do you stop an agent that keeps calling the same function?

Set a limit on automatic function invocation attempts, and detect repeated calls with the same name and arguments. When the loop is detected, stop it and return a message that explains the problem. Log the loop with the request ID, because repeated calls often point to a bad description or an error the function returns without explanation.

## 147: Should you put a model gateway between your app and the provider?

A gateway is a service that handles routing, quotas, logging, caching and key management for all calls to models. It helps large teams that use several providers or need one place to enforce policy. For a small app it adds an extra hop and another service to run, so start without it and add it when the need is clear.

## 148: What do you lose by using provider tool calling directly instead of Semantic Kernel?

You lose the shared plugin model, the filters, the provider-neutral connectors and the built-in agent types. You gain a smaller dependency, direct access to the newest provider features, and fewer layers to debug. If you use only one provider and a few tools, the direct approach is often the better choice.

## 149: How do you upgrade Semantic Kernel safely across versions?

Pin the version in your lock file, read the release notes for breaking changes, and upgrade in a branch with your tests and evaluation set running. Watch for removed features, such as planners, and for changes in connector class names. Upgrade one minor version at a time when the jump is large.

## 150: What would you check first when reviewing a production Semantic Kernel codebase?

Check the trust boundaries first: who can call which functions, where the credentials live and whether user identity comes from the server. Then check the cost and latency limits, the retry and idempotency rules for write functions, and the logs for personal data. Finally, confirm the version is supported and see whether the agent code should move to Microsoft Agent Framework.
