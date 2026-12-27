# CrewAI Interview Questions and Answers

_Last updated: December 9, 2026_

50 interview questions with answers about CrewAI, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target the CrewAI 1.x line (the 1.15 releases, which is the version the official docs at docs.crewai.com cover). All code is Python 3.10 or newer, since CrewAI is a Python framework. Check the official changelog before you rely on a detail, because the API still changes between minor releases.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is CrewAI?](#1-what-is-crewai)
- [2: What are the main building blocks of CrewAI?](#2-what-are-the-main-building-blocks-of-crewai)
- [3: How do you install CrewAI?](#3-how-do-you-install-crewai)
- [4: What Python versions does CrewAI support?](#4-what-python-versions-does-crewai-support)
- [5: What is an agent in CrewAI?](#5-what-is-an-agent-in-crewai)
- [6: What is a task in CrewAI?](#6-what-is-a-task-in-crewai)
- [7: What is a crew?](#7-what-is-a-crew)
- [8: What does kickoff return?](#8-what-does-kickoff-return)
- [9: What is a process in CrewAI?](#9-what-is-a-process-in-crewai)
- [10: What is the default process?](#10-what-is-the-default-process)
- [11: How do you set a hierarchical process?](#11-how-do-you-set-a-hierarchical-process)
- [12: What does the verbose flag do on an agent or crew?](#12-what-does-the-verbose-flag-do-on-an-agent-or-crew)
- [13: How do you pass runtime values into a crew?](#13-how-do-you-pass-runtime-values-into-a-crew)
- [14: What is an LLM in CrewAI and how do you set one?](#14-what-is-an-llm-in-crewai-and-how-do-you-set-one)
- [15: Where do you store the API key for the model provider?](#15-where-do-you-store-the-api-key-for-the-model-provider)
- [16: What is a tool in CrewAI?](#16-what-is-a-tool-in-crewai)
- [17: How do you create a simple custom tool?](#17-how-do-you-create-a-simple-custom-tool)
- [18: How do you attach tools to an agent?](#18-how-do-you-attach-tools-to-an-agent)
- [19: What is the difference between a tool and a task?](#19-what-is-the-difference-between-a-tool-and-a-task)
- [20: What does expected_output do?](#20-what-does-expected_output-do)
- [21: What is context on a task?](#21-what-is-context-on-a-task)
- [22: How do you save a task output to a file?](#22-how-do-you-save-a-task-output-to-a-file)
- [23: What is output_pydantic used for?](#23-what-is-output_pydantic-used-for)
- [24: What is the async_execution flag on a task?](#24-what-is-the-async_execution-flag-on-a-task)
- [25: What is the human_input flag on a task?](#25-what-is-the-human_input-flag-on-a-task)
- [26: What is a flow in CrewAI?](#26-what-is-a-flow-in-crewai)
- [27: How do you define a simple flow?](#27-how-do-you-define-a-simple-flow)
- [28: What does @start do?](#28-what-does-start-do)
- [29: What does @listen do?](#29-what-does-listen-do)
- [30: What does @router do?](#30-what-does-router-do)
- [31: How do you run a flow?](#31-how-do-you-run-a-flow)
- [32: What is the crewai command line tool?](#32-what-is-the-crewai-command-line-tool)
- [33: How do you create a new crew project with the CLI?](#33-how-do-you-create-a-new-crew-project-with-the-cli)
- [34: What does crewai run do?](#34-what-does-crewai-run-do)
- [35: What is the YAML configuration in a CrewAI project?](#35-what-is-the-yaml-configuration-in-a-crewai-project)
- [36: What is @CrewBase?](#36-what-is-crewbase)
- [37: What do the @agent, @task and @crew decorators do?](#37-what-do-the-agent-task-and-crew-decorators-do)
- [38: How do you run a crew built with the decorators?](#38-how-do-you-run-a-crew-built-with-the-decorators)
- [39: What is an Agent in terms of the LLM it uses?](#39-what-is-an-agent-in-terms-of-the-llm-it-uses)
- [40: What is memory in CrewAI?](#40-what-is-memory-in-crewai)
- [41: How do you turn on memory for a crew?](#41-how-do-you-turn-on-memory-for-a-crew)
- [42: Where is memory stored by default?](#42-where-is-memory-stored-by-default)
- [43: What is knowledge in CrewAI?](#43-what-is-knowledge-in-crewai)
- [44: How do you add a text knowledge source?](#44-how-do-you-add-a-text-knowledge-source)
- [45: What is the difference between crew level and agent level knowledge?](#45-what-is-the-difference-between-crew-level-and-agent-level-knowledge)
- [46: What is a guardrail on a task?](#46-what-is-a-guardrail-on-a-task)
- [47: What is max_iter on an agent?](#47-what-is-max_iter-on-an-agent)
- [48: What does allow_delegation do?](#48-what-does-allow_delegation-do)
- [49: How do you stream the output of a crew or flow?](#49-how-do-you-stream-the-output-of-a-crew-or-flow)
- [50: What is a good first project to build with CrewAI?](#50-what-is-a-good-first-project-to-build-with-crewai)

### Moderate Questions (51-100)

- [51: How do you choose between sequential and hierarchical processes?](#51-how-do-you-choose-between-sequential-and-hierarchical-processes)
- [52: How does the hierarchical manager decide which agent gets a task?](#52-how-does-the-hierarchical-manager-decide-which-agent-gets-a-task)
- [53: What is planning on a crew and when should you use it?](#53-what-is-planning-on-a-crew-and-when-should-you-use-it)
- [54: How do you pick the right LLM for each agent?](#54-how-do-you-pick-the-right-llm-for-each-agent)
- [55: How do you make an agent use a model from a local server such as Ollama?](#55-how-do-you-make-an-agent-use-a-model-from-a-local-server-such-as-ollama)
- [56: What does output_pydantic give you that plain text does not?](#56-what-does-output_pydantic-give-you-that-plain-text-does-not)
- [57: How do you pass data from one task to the next when the output is structured?](#57-how-do-you-pass-data-from-one-task-to-the-next-when-the-output-is-structured)
- [58: How do you read the output of one task after the crew finishes?](#58-how-do-you-read-the-output-of-one-task-after-the-crew-finishes)
- [59: What is kickoff_for_each and when do you use it?](#59-what-is-kickoff_for_each-and-when-do-you-use-it)
- [60: How do you run many crew jobs at the same time?](#60-how-do-you-run-many-crew-jobs-at-the-same-time)
- [61: What is the difference between kickoff_async and akickoff?](#61-what-is-the-difference-between-kickoff_async-and-akickoff)
- [62: How do you save the logs of a crew run to a file?](#62-how-do-you-save-the-logs-of-a-crew-run-to-a-file)
- [63: How do you keep a crew run from costing too much?](#63-how-do-you-keep-a-crew-run-from-costing-too-much)
- [64: What is max_execution_time on an agent?](#64-what-is-max_execution_time-on-an-agent)
- [65: What does a tool error look like to the agent?](#65-what-does-a-tool-error-look-like-to-the-agent)
- [66: How do you write a tool class instead of a decorator?](#66-how-do-you-write-a-tool-class-instead-of-a-decorator)
- [67: Why does the input schema matter for a tool?](#67-why-does-the-input-schema-matter-for-a-tool)
- [68: How do you use an existing tool package in CrewAI?](#68-how-do-you-use-an-existing-tool-package-in-crewai)
- [69: How do you restrict which tools a task can use?](#69-how-do-you-restrict-which-tools-a-task-can-use)
- [70: What is a common way to debug a crew that returns a wrong answer?](#70-what-is-a-common-way-to-debug-a-crew-that-returns-a-wrong-answer)
- [71: How do you test a crew without spending money on model calls?](#71-how-do-you-test-a-crew-without-spending-money-on-model-calls)
- [72: What does the crewai train command do?](#72-what-does-the-crewai-train-command-do)
- [73: What does crewai replay do?](#73-what-does-crewai-replay-do)
- [74: How do you reset memory during development?](#74-how-do-you-reset-memory-during-development)
- [75: Why can a memory store break after you change the embedder?](#75-why-can-a-memory-store-break-after-you-change-the-embedder)
- [76: How do you set the embedder for memory?](#76-how-do-you-set-the-embedder-for-memory)
- [77: How do agents keep their own memory apart from the crew memory?](#77-how-do-agents-keep-their-own-memory-apart-from-the-crew-memory)
- [78: How does knowledge differ from memory?](#78-how-does-knowledge-differ-from-memory)
- [79: How do you pick a chunk size and overlap for knowledge sources?](#79-how-do-you-pick-a-chunk-size-and-overlap-for-knowledge-sources)
- [80: How do you add a PDF to a crew as knowledge?](#80-how-do-you-add-a-pdf-to-a-crew-as-knowledge)
- [81: What does knowledge_sources on an agent do?](#81-what-does-knowledge_sources-on-an-agent-do)
- [82: How do you handle a knowledge source that changes often?](#82-how-do-you-handle-a-knowledge-source-that-changes-often)
- [83: What is a flow state and why use a Pydantic state model?](#83-what-is-a-flow-state-and-why-use-a-pydantic-state-model)
- [84: How do you call a crew from inside a flow?](#84-how-do-you-call-a-crew-from-inside-a-flow)
- [85: What do or_ and and_ do in a listener?](#85-what-do-or_-and-and_-do-in-a-listener)
- [86: How does @persist help a flow?](#86-how-does-persist-help-a-flow)
- [87: What is @human_feedback used for in a flow?](#87-what-is-human_feedback-used-for-in-a-flow)
- [88: What is the emit option in @human_feedback?](#88-what-is-the-emit-option-in-human_feedback)
- [89: How do you handle an error in a flow step?](#89-how-do-you-handle-an-error-in-a-flow-step)
- [90: When should you use a flow instead of one crew with many tasks?](#90-when-should-you-use-a-flow-instead-of-one-crew-with-many-tasks)
- [91: What is the risk of putting too much work in one agent?](#91-what-is-the-risk-of-putting-too-much-work-in-one-agent)
- [92: How do you make agent output consistent across runs?](#92-how-do-you-make-agent-output-consistent-across-runs)
- [93: What is a guardrail function and what should it return?](#93-what-is-a-guardrail-function-and-what-should-it-return)
- [94: How do you limit the number of retries for a guardrail?](#94-how-do-you-limit-the-number-of-retries-for-a-guardrail)
- [95: How do you run a crew from a web server such as FastAPI?](#95-how-do-you-run-a-crew-from-a-web-server-such-as-fastapi)
- [96: Why should long crew runs not be tied to an HTTP request?](#96-why-should-long-crew-runs-not-be-tied-to-an-http-request)
- [97: How do you keep API keys safe in a CrewAI project?](#97-how-do-you-keep-api-keys-safe-in-a-crewai-project)
- [98: How do you choose between CrewAI and LangGraph for a project?](#98-how-do-you-choose-between-crewai-and-langgraph-for-a-project)
- [99: How do you compare the output quality of two models for the same crew?](#99-how-do-you-compare-the-output-quality-of-two-models-for-the-same-crew)
- [100: What should you check before you deploy a crew to production?](#100-what-should-you-check-before-you-deploy-a-crew-to-production)

### Advanced Questions (101-150)

- [101: How does a crew run tasks internally in the sequential process?](#101-how-does-a-crew-run-tasks-internally-in-the-sequential-process)
- [102: What happens inside an agent's loop when it calls a tool?](#102-what-happens-inside-an-agents-loop-when-it-calls-a-tool)
- [103: Why does an agent sometimes call the same tool again and again?](#103-why-does-an-agent-sometimes-call-the-same-tool-again-and-again)
- [104: How does the hierarchical process differ in its execution path?](#104-how-does-the-hierarchical-process-differ-in-its-execution-path)
- [105: What are the main sources of nondeterminism in a crew run?](#105-what-are-the-main-sources-of-nondeterminism-in-a-crew-run)
- [106: How would you design a crew to handle a large document that does not fit in one context window?](#106-how-would-you-design-a-crew-to-handle-a-large-document-that-does-not-fit-in-one-context-window)
- [107: What are the trade-offs between using knowledge and writing a retrieval tool yourself?](#107-what-are-the-trade-offs-between-using-knowledge-and-writing-a-retrieval-tool-yourself)
- [108: How would you isolate data between two customers who use the same crew?](#108-how-would-you-isolate-data-between-two-customers-who-use-the-same-crew)
- [109: How do you defend a crew against prompt injection from a web page or document?](#109-how-do-you-defend-a-crew-against-prompt-injection-from-a-web-page-or-document)
- [110: What security risk comes with giving an agent a code execution tool?](#110-what-security-risk-comes-with-giving-an-agent-a-code-execution-tool)
- [111: How does CrewAI handle a tool that raises an exception?](#111-how-does-crewai-handle-a-tool-that-raises-an-exception)
- [112: How would you add retries with backoff to a tool that calls an external API?](#112-how-would-you-add-retries-with-backoff-to-a-tool-that-calls-an-external-api)
- [113: How do you control cost when many agents call models in parallel?](#113-how-do-you-control-cost-when-many-agents-call-models-in-parallel)
- [114: How would you scale a crew to thousands of jobs per hour?](#114-how-would-you-scale-a-crew-to-thousands-of-jobs-per-hour)
- [115: How does memory affect latency for each task?](#115-how-does-memory-affect-latency-for-each-task)
- [116: How would you test a flow that depends on a crew?](#116-how-would-you-test-a-flow-that-depends-on-a-crew)
- [117: How do you make a flow resumable after a crash?](#117-how-do-you-make-a-flow-resumable-after-a-crash)
- [118: What is the risk of a step with side effects in a flow that can resume?](#118-what-is-the-risk-of-a-step-with-side-effects-in-a-flow-that-can-resume)
- [119: How would you route a flow based on a score from an LLM?](#119-how-would-you-route-a-flow-based-on-a-score-from-an-llm)
- [120: How would you run a flow that loops until a draft is good enough?](#120-how-would-you-run-a-flow-that-loops-until-a-draft-is-good-enough)
- [121: How does the or_ join differ from running steps in sequence?](#121-how-does-the-or_-join-differ-from-running-steps-in-sequence)
- [122: How do you structure a large project that has many crews and flows?](#122-how-do-you-structure-a-large-project-that-has-many-crews-and-flows)
- [123: How do you version prompts and crew definitions?](#123-how-do-you-version-prompts-and-crew-definitions)
- [124: How would you evaluate the quality of a crew's output?](#124-how-would-you-evaluate-the-quality-of-a-crews-output)
- [125: What is a good way to find which agent in a crew caused a bad final answer?](#125-what-is-a-good-way-to-find-which-agent-in-a-crew-caused-a-bad-final-answer)
- [126: How would you add a human approval step before an agent sends an email?](#126-how-would-you-add-a-human-approval-step-before-an-agent-sends-an-email)
- [127: What does kickoff_for_each do to shared state between runs?](#127-what-does-kickoff_for_each-do-to-shared-state-between-runs)
- [128: How would you migrate a project from an older crew style to the flow based style?](#128-how-would-you-migrate-a-project-from-an-older-crew-style-to-the-flow-based-style)
- [129: What are the main risks of a long chain of agents?](#129-what-are-the-main-risks-of-a-long-chain-of-agents)
- [130: How do you decide between context and memory for passing information?](#130-how-do-you-decide-between-context-and-memory-for-passing-information)
- [131: How would you recover when the model provider has an outage in the middle of a crew run?](#131-how-would-you-recover-when-the-model-provider-has-an-outage-in-the-middle-of-a-crew-run)
- [132: What does the planning_llm setting trade off against the main LLM?](#132-what-does-the-planning_llm-setting-trade-off-against-the-main-llm)
- [133: How do you limit the damage of a runaway agent that keeps spending tokens?](#133-how-do-you-limit-the-damage-of-a-runaway-agent-that-keeps-spending-tokens)
- [134: How do you use the tracing setting on a crew in a team setting?](#134-how-do-you-use-the-tracing-setting-on-a-crew-in-a-team-setting)
- [135: What is the difference between a crew level guardrail and a flow level check?](#135-what-is-the-difference-between-a-crew-level-guardrail-and-a-flow-level-check)
- [136: How would you design a support assistant that answers from a company policy handbook?](#136-how-would-you-design-a-support-assistant-that-answers-from-a-company-policy-handbook)
- [137: What are the trade-offs of running a crew inside a serverless function?](#137-what-are-the-trade-offs-of-running-a-crew-inside-a-serverless-function)
- [138: How do you keep the vector store from growing without limit?](#138-how-do-you-keep-the-vector-store-from-growing-without-limit)
- [139: How would you approach the cold start time of a crew with heavy dependencies?](#139-how-would-you-approach-the-cold-start-time-of-a-crew-with-heavy-dependencies)
- [140: What is the effect of async_execution on the order of outputs?](#140-what-is-the-effect-of-async_execution-on-the-order-of-outputs)
- [141: Why might two parallel tasks write to the same output file?](#141-why-might-two-parallel-tasks-write-to-the-same-output-file)
- [142: How do you test a custom tool that calls a real API?](#142-how-do-you-test-a-custom-tool-that-calls-a-real-api)
- [143: What is the danger of giving an agent a tool that accepts a free form SQL string?](#143-what-is-the-danger-of-giving-an-agent-a-tool-that-accepts-a-free-form-sql-string)
- [144: How would you handle a task that must return a result within two seconds?](#144-how-would-you-handle-a-task-that-must-return-a-result-within-two-seconds)
- [145: How do you decide the number of agents in a crew?](#145-how-do-you-decide-the-number-of-agents-in-a-crew)
- [146: How would you design a crew that uses both a fast model and a slow, careful model?](#146-how-would-you-design-a-crew-that-uses-both-a-fast-model-and-a-slow-careful-model)
- [147: What do you check when a crew gives different answers on the same input?](#147-what-do-you-check-when-a-crew-gives-different-answers-on-the-same-input)
- [148: What are the main limits of using CrewAI for a long running background system?](#148-what-are-the-main-limits-of-using-crewai-for-a-long-running-background-system)
- [149: How would you explain to a manager when to use CrewAI and when to use a simple model call?](#149-how-would-you-explain-to-a-manager-when-to-use-crewai-and-when-to-use-a-simple-model-call)
- [150: What would you check first when you inherit an existing CrewAI project?](#150-what-would-you-check-first-when-you-inherit-an-existing-crewai-project)

---

# Easy Questions (1-50)

## 1: What is CrewAI?

CrewAI is an open source Python framework for building teams of AI agents that work together on a goal. You describe each agent with a role, a goal and a backstory, give each agent a set of tasks and tools, and group them into a crew. The crew runs the tasks and passes results between agents. CrewAI also has Flows, which let you control the steps of a larger application in code.

## 2: What are the main building blocks of CrewAI?

The main building blocks are agents, tasks, tools, crews, processes, flows, memory and knowledge. An agent is the worker. A task is a unit of work with a description and an expected output. A tool is a function an agent can call. A crew groups agents and tasks and runs them under a process. A flow is an event driven workflow that can call one or more crews.

## 3: How do you install CrewAI?

You install the package with pip or uv. The package name is `crewai`. The optional `tools` extra adds the ready made tool package.

```bash
pip install crewai
pip install 'crewai[tools]'
```

The official docs also show a uv based install, and the `crewai` CLI comes with the package.

## 4: What Python versions does CrewAI support?

CrewAI 1.x needs Python 3.10 or newer, with an upper limit set in the package metadata. Check the `requires-python` value in the release you install, because the limit changes between releases.

## 5: What is an agent in CrewAI?

An agent is an LLM powered worker with a role, a goal, and a backstory. These three fields shape the system prompt the agent gets. The agent also has an LLM, a list of tools, and settings like `verbose`, `max_iter` and `allow_delegation`. An agent does nothing on its own. It only runs when a task is assigned to it inside a crew.

```python
from crewai import Agent

researcher = Agent(
    role="Market Researcher",
    goal="Find recent facts about {topic}",
    backstory="You have ten years of experience in tech market research.",
    verbose=True,
)
```

## 6: What is a task in CrewAI?

A task is a unit of work. It has a `description` that tells the agent what to do, an `expected_output` that describes the result, and an `agent` that will do the work. You can also set context, output format, and a file to save to. Tasks are the main way you control what the crew does.

```python
from crewai import Task

research_task = Task(
    description="Research the latest news about {topic}.",
    expected_output="A bullet list of five key facts with sources.",
    agent=researcher,
)
```

## 7: What is a crew?

A crew is a group of agents and tasks that run together. You create it with the `Crew` class, pass in the `agents` and `tasks` lists, and call `kickoff()` to run it. The crew decides how the tasks run based on its process setting.

```python
from crewai import Crew

crew = Crew(
    agents=[researcher],
    tasks=[research_task],
)

result = crew.kickoff(inputs={"topic": "solid state batteries"})
print(result.raw)
```

## 8: What does kickoff return?

`kickoff()` returns a `CrewOutput` object. The most common field is `raw`, which holds the final text. The object also has `tasks_output` with the output of each task, and `token_usage` with usage numbers. If you set `output_pydantic` on the last task, the parsed object is in the `pydantic` field.

## 9: What is a process in CrewAI?

A process is the rule for how the tasks in a crew run. CrewAI has two process types: `sequential` and `hierarchical`. In a sequential process, tasks run one after another in the order you listed them. In a hierarchical process, a manager agent plans the work and gives tasks to the other agents.

## 10: What is the default process?

The default process is sequential. If you do not set `process`, the crew runs tasks in the order they appear in the `tasks` list.

## 11: How do you set a hierarchical process?

You set `process=Process.hierarchical` on the crew and give the crew a manager. You can pass `manager_llm` and let CrewAI create the manager, or pass `manager_agent` with your own agent. Without a manager, the hierarchical process fails.

```python
from crewai import Crew, Process

crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    process=Process.hierarchical,
    manager_llm="openai/gpt-4o",
)
```

## 12: What does the verbose flag do on an agent or crew?

`verbose` turns on detailed logs. The logs show the agent's thoughts, the tools it calls, and the results it gets back. It is useful when you debug a crew. You should turn it off in production, because the logs can be long and can include sensitive data.

## 13: How do you pass runtime values into a crew?

You use placeholders in the text, such as `{topic}`, and pass a dictionary to `kickoff()` with the same keys. CrewAI fills in the placeholders in the agent and task text before the run starts. This keeps the crew definition reusable.

## 14: What is an LLM in CrewAI and how do you set one?

Each agent uses an LLM to think and write. You create one with the `LLM` class from `crewai`, and you pass the model name in the form `provider/model`. You can also pass a model name string directly to the `llm` field on an agent. If you do not set one, CrewAI uses a default model, which depends on the version.

```python
from crewai import Agent, LLM

llm = LLM(model="openai/gpt-4o-mini", temperature=0.2)

writer = Agent(
    role="Writer",
    goal="Write short summaries",
    backstory="You write clear summaries for busy readers.",
    llm=llm,
)
```

## 15: Where do you store the API key for the model provider?

You store the key in an environment variable, such as `OPENAI_API_KEY`, or in a `.env` file that your app loads. You should never write the key in the code or commit it to git. CrewAI reads the variable that the provider SDK expects.

## 16: What is a tool in CrewAI?

A tool is a function that an agent can call during a task. The agent decides when to use a tool based on the tool's name and description. Tools let agents search the web, read files, call APIs or run code. A tool gives an agent access to something outside the LLM.

## 17: How do you create a simple custom tool?

The easiest way is the `@tool` decorator from `crewai.tools`. You write a function with type hints and a docstring. The docstring is sent to the LLM, so it should say clearly what the tool does and what it returns.

```python
from crewai.tools import tool

@tool("Word counter")
def count_words(text: str) -> int:
    """Count the number of words in the given text."""
    return len(text.split())
```

## 18: How do you attach tools to an agent?

You pass a list of tool objects to the `tools` argument of the `Agent`. An agent can only use the tools in its list. If a task needs a tool, the agent that runs the task must have it.

## 19: What is the difference between a tool and a task?

A task is the job to be done, and it has a description and an expected result. A tool is a capability that an agent can use while it works on a task. A task can use zero or many tools. A tool is never assigned to run on its own.

## 20: What does expected_output do?

`expected_output` tells the agent what the finished task should look like, such as a list, a JSON object or a short paragraph. The agent uses it as guidance when it writes the answer. Clear expected output makes results more consistent, especially when a later task reads them.

## 21: What is context on a task?

`context` is a list of other tasks whose outputs the current task should read. When the current task runs, CrewAI adds the outputs of those tasks to the prompt. This is how one task uses the results of an earlier one. You can also use it to pass a task that runs later in the list.

```python
write_task = Task(
    description="Write a short article from the research.",
    expected_output="An article of about 300 words.",
    agent=writer,
    context=[research_task],
)
```

## 22: How do you save a task output to a file?

You set `output_file` on the task. When the task finishes, CrewAI writes its output to that path. This is useful for reports and for debugging, because you can see exactly what one task produced.

```python
report_task = Task(
    description="Write the final report.",
    expected_output="A markdown report.",
    agent=writer,
    output_file="output/report.md",
)
```

## 23: What is output_pydantic used for?

`output_pydantic` tells CrewAI to parse the task output into a Pydantic model. You pass a Pydantic class, and the result is available as a typed object. This is helpful when your code needs fields, not free text.

## 24: What is the async_execution flag on a task?

When `async_execution=True`, the task starts without waiting for the previous task to finish. CrewAI runs it in the background and waits for it later, when a task that needs its output runs. It is useful for tasks that do not depend on each other.

## 25: What is the human_input flag on a task?

When `human_input=True`, the crew pauses after the task finishes and asks a person to review the output in the terminal. The person can approve the result or send feedback, and the agent then revises it. Use it when a person must check the result before the crew moves on.

## 26: What is a flow in CrewAI?

A flow is a Python class that controls the steps of an application. You write methods, mark some as entry points, and connect the others to the results of earlier steps. A flow can call a crew, run plain Python code, or call an LLM directly. Flows give you explicit control over order, branching and state, which a single crew does not give you.

## 27: How do you define a simple flow?

You subclass `Flow` from `crewai.flow.flow`, mark the first method with `@start()`, and mark the next methods with `@listen(...)`. The `@listen` decorator takes the name of the method it reacts to. Each method's return value is passed to the listeners.

```python
from crewai.flow.flow import Flow, listen, start

class SimpleFlow(Flow):
    @start()
    def generate_topic(self):
        return "solar power"

    @listen(generate_topic)
    def write_summary(self, topic):
        return f"A short summary about {topic}."

flow = SimpleFlow()
result = flow.kickoff()
print(result)
```

## 28: What does @start do?

`@start()` marks a method as an entry point. When the flow runs, every start method runs. A start method can also be gated, so it runs only after another method or router label finishes.

## 29: What does @listen do?

`@listen` marks a method that runs after another method finishes. You pass the method object or its name. The listener receives the return value of the method it listens to as an argument.

## 30: What does @router do?

`@router` marks a method that picks the next path. It returns a label string, and CrewAI runs the methods that listen to that label. It is how you add branching to a flow, such as sending a request to one path when it is a question and another path when it is a complaint.

## 31: How do you run a flow?

You create an instance of the flow class and call `kickoff()`. You can pass an `inputs` dictionary, and the values are placed into the flow state. The method returns the output of the last method that finished.

```python
flow = SimpleFlow()
result = flow.kickoff(inputs={"topic": "wind power"})
```

## 32: What is the crewai command line tool?

The `crewai` CLI comes with the package. It creates new projects, runs crews and flows, and manages memory and training. Common commands are `crewai create crew <name>`, `crewai create flow <name>`, `crewai run` and `crewai reset-memories`.

## 33: How do you create a new crew project with the CLI?

You run `crewai create crew my_project`. The command makes a folder with a `pyproject.toml`, a `config` folder with `agents.yaml` and `tasks.yaml`, and a `crew.py` file that uses the decorators. Then you run `crewai run` from inside the project folder to start it.

## 34: What does crewai run do?

`crewai run` starts the project in the current folder. It finds the entry point defined in the project and runs it. It is the normal way to start a project created with the CLI.

## 35: What is the YAML configuration in a CrewAI project?

Many projects keep agent and task text in YAML files. The usual files are `config/agents.yaml` and `config/tasks.yaml`. Each agent has a key with a role, goal and backstory, and each task has a description and expected output. The Python code loads these files, so you can change the text without changing the code.

```yaml
# config/agents.yaml
researcher:
  role: >
    {topic} Researcher
  goal: >
    Find the latest facts about {topic}
  backstory: >
    You work as a careful researcher who checks every source.
```

## 36: What is @CrewBase?

`@CrewBase` is a class decorator from `crewai.project`. You put it on a class that holds your agents and tasks. It reads the YAML files and lets you define agents and tasks with the `@agent`, `@task` and `@crew` decorators.

## 37: What do the @agent, @task and @crew decorators do?

Inside a `@CrewBase` class, `@agent` marks a method that returns an `Agent`. `@task` marks a method that returns a `Task`. `@crew` marks the method that returns the `Crew`. The crew method usually collects all agents and tasks with `self.agents` and `self.tasks`.

## 38: How do you run a crew built with the decorators?

You create the crew class and call `.crew()` to get the `Crew` object, then call `kickoff()` on it. The generated `main.py` in the CLI template does this for you. Inputs go into `kickoff(inputs=...)`.

```python
from my_project.crew import MyProjectCrew

result = MyProjectCrew().crew().kickoff(inputs={"topic": "electric buses"})
```

## 39: What is an Agent in terms of the LLM it uses?

The agent uses the model you set in its `llm` field. If you leave it out, the agent falls back to the default model for that version. Each agent can use a different model, which lets you use a cheap model for simple steps and a strong model for hard ones.

## 40: What is memory in CrewAI?

Memory lets agents keep facts between tasks and between runs. After a task, CrewAI extracts facts and stores them. Before a new task, it looks up stored facts that are related and adds them to the prompt. Without memory, each run starts with no knowledge of earlier runs.

## 41: How do you turn on memory for a crew?

You set `memory=True` on the `Crew`. CrewAI then creates a default memory object and uses the embedder settings from the crew. The first time you use it, the default embedder needs an API key for its provider.

```python
crew = Crew(
    agents=[researcher],
    tasks=[research_task],
    memory=True,
)
```

## 42: Where is memory stored by default?

The default storage is LanceDB, in a `.crewai/memory` folder in the working directory. You can change the location with the `storage` argument or with the `CREWAI_STORAGE_DIR` environment variable. The folder should be kept out of git.

## 43: What is knowledge in CrewAI?

Knowledge is a set of source documents that agents can search at run time. You give the crew or an agent a list of knowledge sources, such as text, PDF or CSV files. CrewAI splits the documents into chunks, creates embeddings, and retrieves the matching chunks when an agent needs them. It is a built in form of retrieval augmented generation.

## 44: How do you add a text knowledge source?

You import a source class such as `StringKnowledgeSource` from `crewai.knowledge.source.string_knowledge_source` and pass a list of them to `knowledge_sources`. This is the simplest way to test a knowledge setup before you add real files.

```python
from crewai.knowledge.source.string_knowledge_source import StringKnowledgeSource

facts = StringKnowledgeSource(
    content="Our office opens at 8 AM and closes at 5 PM.",
)

crew = Crew(
    agents=[support_agent],
    tasks=[support_task],
    knowledge_sources=[facts],
)
```

## 45: What is the difference between crew level and agent level knowledge?

Crew level knowledge is shared by every agent in the crew. Agent level knowledge is only visible to the agent that has it. Use crew level knowledge for facts that all agents need, and agent level knowledge for material that only one role should read.

## 46: What is a guardrail on a task?

A guardrail is a check that runs on a task's output before the task is marked as done. It can be a Python function that returns a pass or a fail result. If the check fails, the agent gets feedback and tries again. Guardrails help you enforce rules such as a word limit or a required format.

## 47: What is max_iter on an agent?

`max_iter` is the maximum number of reasoning and tool calling loops the agent can run for one task. When the limit is reached, the agent stops and returns its best answer so far. It protects you from an agent that loops forever.

## 48: What does allow_delegation do?

When `allow_delegation=True`, the agent can hand part of its work to other agents in the crew. The default is `False`. Turn it on only when the crew needs a coordinator agent, because it adds more LLM calls and can make runs longer and harder to predict.

## 49: How do you stream the output of a crew or flow?

For a flow, you can call `kickoff()` with the stream setting to get a streaming object. You then loop over the chunks and print them as they come in. Streaming helps with long runs, because users see progress before the final result is ready.

## 50: What is a good first project to build with CrewAI?

A good first project is a small crew with two or three agents and three tasks, such as a researcher, a writer and a reviewer. Use one sequential process, add one custom tool and turn on `verbose`. Once that works, add memory, then a flow that calls the crew. This order helps you learn one concept at a time.

# Moderate Questions (51-100)

## 51: How do you choose between sequential and hierarchical processes?

Use sequential when the steps are known in advance and each step depends on the last one. It is cheaper, faster to debug and easier to predict. Use hierarchical when the work is not known ahead of time and a manager must split it up and decide who does what. Hierarchical runs cost more LLM calls, because the manager thinks before each delegation, so start with sequential unless you need the extra planning.

## 52: How does the hierarchical manager decide which agent gets a task?

The manager is an LLM. It reads the goal, the agent roles and the tasks, then decides which agent to delegate to. It also reviews the output and can ask for a revision. Because the decision is made by an LLM, the choice can change between runs, so write clear agent roles and goals to guide it.

## 53: What is planning on a crew and when should you use it?

When `planning=True`, CrewAI creates a plan before the crew starts. An AgentPlanner uses the `planning_llm` to write steps for each task, then adds those steps to the task descriptions. It helps with long or open ended goals. It adds one or more LLM calls before the run, so use it when the extra cost is worth a better plan.

## 54: How do you pick the right LLM for each agent?

Pick a small, cheap model for simple steps such as formatting or extraction, and a larger model for research, reasoning and writing. Set each model in the agent's `llm` field. Measure the result quality on a few real inputs before you change the models, because a cheaper model can fail on tasks that need careful reasoning.

## 55: How do you make an agent use a model from a local server such as Ollama?

You create an `LLM` with the provider prefix and the local model name, and pass the base URL the server uses. CrewAI sends requests through LiteLLM, so any provider that LiteLLM supports can be used with the same pattern. Check the current provider docs for the exact prefix and base URL setting, because they change between releases.

```python
from crewai import LLM

local_llm = LLM(
    model="ollama/llama3.1",
    base_url="http://localhost:11434",
)
```

## 56: What does output_pydantic give you that plain text does not?

It gives a typed object that your code can use directly. The agent is asked to return JSON that matches the model, and CrewAI validates it. You get field access, type checks and clear errors when the output is wrong. Plain text is easier to read, but code cannot safely use it without parsing.

## 57: How do you pass data from one task to the next when the output is structured?

You set `output_pydantic` on the first task, then list that task in `context` of the second task. CrewAI passes the structured output as part of the prompt. For code that needs the values, read the `pydantic` field on the task output after the run.

## 58: How do you read the output of one task after the crew finishes?

After `kickoff()` returns, you read `result.tasks_output`. It is a list with one entry per task, in the same order. Each entry has the raw text and, when set, the parsed Pydantic object. Use this when you need the middle results, not just the final text.

## 59: What is kickoff_for_each and when do you use it?

`kickoff_for_each` runs the same crew once for each item in a list of inputs. It runs the runs one after another, and it returns a list of outputs. Use it for batch jobs, such as writing one summary for each product in a catalog. For parallel runs, use the async methods instead.

## 60: How do you run many crew jobs at the same time?

You use `kickoff_async()` or `akickoff()` inside an `asyncio` program and gather the coroutines. `kickoff_async()` wraps the synchronous code in a thread, while `akickoff()` is native async all the way down and is the better choice for high concurrency. Limit the number of parallel runs, because each run makes many LLM calls and can hit rate limits.

## 61: What is the difference between kickoff_async and akickoff?

`kickoff_async` runs the synchronous crew in a worker thread through `asyncio.to_thread`. `akickoff` uses async code from start to finish. Under heavy load, `akickoff` handles many runs with less overhead. For a small app, either works.

## 62: How do you save the logs of a crew run to a file?

You set `output_log_file` on the crew to `True` or to a file path. If the path ends with `.json`, CrewAI writes JSON logs, otherwise it writes plain text. This is useful for later review and for bug reports.

## 63: How do you keep a crew run from costing too much?

Set `max_iter` and `max_execution_time` on agents to limit how long they run. Use cheaper models for simple tasks, and keep the task descriptions short. Turn off memory and planning when you do not need them, and check the `token_usage` on the crew output after each test run.

## 64: What is max_execution_time on an agent?

It is the maximum number of seconds an agent can spend on one task. When the time runs out, the agent stops and CrewAI reports the task as not finished. It is a safety net against a slow tool or a model that keeps retrying.

## 65: What does a tool error look like to the agent?

When a tool raises an exception, CrewAI catches it and sends the error message back to the agent as the tool result. The agent can then try again with different input, call another tool or give up. Write clear error messages in your tools, because the agent reads them and decides what to do next.

## 66: How do you write a tool class instead of a decorator?

You subclass `BaseTool` from `crewai.tools`, set the `name` and `description` fields, and add an `args_schema` that is a Pydantic model for the inputs. You then implement the `_run` method. A class is a better fit when the tool needs setup, such as a client object, or when the inputs need validation.

```python
from pydantic import BaseModel, Field
from crewai.tools import BaseTool

class SearchInput(BaseModel):
    query: str = Field(description="The search text")

class SearchTool(BaseTool):
    name: str = "Search tool"
    description: str = "Search the internal document index."
    args_schema: type[BaseModel] = SearchInput

    def _run(self, query: str) -> str:
        return f"Results for {query}"
```

## 67: Why does the input schema matter for a tool?

The schema tells the LLM the name, type and meaning of each argument. The model uses it to build the call. A vague or missing description makes the agent pass the wrong values. Pydantic fields with a `description` help the model get the arguments right.

## 68: How do you use an existing tool package in CrewAI?

You install the tools package and import the tool class you need. Then you add an instance of that class to the agent's `tools` list. Some tools need an API key in an environment variable. Read the tool's docs for the variable names, because they differ between tools.

## 69: How do you restrict which tools a task can use?

Tools are set on the agent, not on the task. To limit what a task can do, give the agent only the tools it needs for that role. If one task needs a tool that another agent must not have, put that task on a different agent.

## 70: What is a common way to debug a crew that returns a wrong answer?

Turn on `verbose`, then read the agent's reasoning for each step. Check the tool calls and the text returned by each tool. Look at the `tasks_output` to find the first task that went wrong, because later tasks often repeat its error. Fix the earliest bad output first.

## 71: How do you test a crew without spending money on model calls?

You can mock the LLM by replacing the `llm` value with a fake object that returns fixed text, or by testing the tools and flow logic alone. The `crewai test` command runs the crew for a number of iterations and reports the results, but it still uses your model. Use mocks for unit tests and `crewai test` for checks that need the real model.

## 72: What does the crewai train command do?

`crewai train` runs the crew for a number of iterations and asks you for feedback after each one. CrewAI saves the feedback and uses it to improve the agent's behavior in later runs. The saved data is stored in a file that you pass to the training command. You should run it on realistic inputs, because the feedback shapes future runs.

## 73: What does crewai replay do?

`crewai replay` restarts a crew run from a chosen task, using the saved state of the earlier run. You use it when a late task fails and you want to try it again without running the early tasks. It needs the task id from the earlier run.

## 74: How do you reset memory during development?

You run `crewai reset-memories` from the project folder, with flags for the memory type you want to clear. You can also call `crew.reset_memories(command_type="memory")` in code. Reset memory when you change the embedder, because vectors from different models do not match.

## 75: Why can a memory store break after you change the embedder?

Each embedder creates vectors with a fixed number of dimensions. A store that was built with one size cannot be searched with vectors of another size. The fix is to reset the memory or to use the same embedder that built it. Plan the embedder choice early, so you do not need to reset later.

## 76: How do you set the embedder for memory?

You pass an `embedder` dictionary to `Memory(...)` or to the crew when you use `memory=True`. The dictionary has a `provider` key and a `config` with the model name. Providers include OpenAI, Ollama, Azure, Google, Cohere and others. Check the current list in the docs, because it grows with each release.

```python
from crewai import Crew
from crewai.memory import Memory

crew = Crew(
    agents=[researcher],
    tasks=[research_task],
    memory=Memory(embedder={"provider": "ollama", "config": {"model_name": "nomic-embed-text"}}),
)
```

## 77: How do agents keep their own memory apart from the crew memory?

You give an agent a scoped view of the memory, such as `memory.scope("/agent/researcher")`. The agent then reads and writes under that path. Other agents do not see its facts unless they read the same scope. This keeps one role's notes from mixing with another role's.

## 78: How does knowledge differ from memory?

Knowledge is a fixed set of documents that you load on purpose, such as manuals or policies. Memory is what the agents learn during and between runs, such as user preferences or past results. Knowledge answers questions from documents you supply. Memory keeps track of what happened.

## 79: How do you pick a chunk size and overlap for knowledge sources?

Chunk size controls how much text goes into one embedding. Small chunks find exact facts well but lose context. Large chunks keep context but can hide the exact fact. Start with a moderate size, test with real questions, and adjust. Overlap helps when a fact is split across a chunk boundary.

## 80: How do you add a PDF to a crew as knowledge?

You import `PDFKnowledgeSource` from `crewai.knowledge.source.pdf_knowledge_source`, give it the file path, and pass it in a list to `knowledge_sources`. The file is parsed, split into chunks and embedded. Scanned PDFs without text need OCR first, because the parser reads only the text layer.

## 81: What does knowledge_sources on an agent do?

It gives that one agent its own documents. Only that agent searches them during its tasks. Use it when a role needs material that other roles should not see, such as a legal agent with a contract library.

## 82: How do you handle a knowledge source that changes often?

You can rebuild the knowledge index when the files change, by deleting the stored index and running the crew again. A simpler approach is to read the changing data with a custom tool at run time, because a tool always reads the current file. Keep the stable reference documents in knowledge and the changing data in tools.

## 83: What is a flow state and why use a Pydantic state model?

A flow state holds the data that the flow methods share. You can keep it as a plain dictionary on `self.state`, or define a Pydantic model and subclass `Flow[YourState]`. The model gives you field names, types and default values, so typos and wrong types are caught early.

```python
from pydantic import BaseModel
from crewai.flow.flow import Flow, start

class ArticleState(BaseModel):
    topic: str = ""
    draft: str = ""

class ArticleFlow(Flow[ArticleState]):
    @start()
    def set_topic(self):
        self.state.topic = "rooftop gardens"
```

## 84: How do you call a crew from inside a flow?

You write a method that creates the crew, calls `kickoff()` with inputs taken from the flow state, and returns the result. The next method can then read the crew output from its argument or from the state. This keeps the flow in charge of order and branching, while the crew does the detailed agent work.

```python
from crewai.flow.flow import Flow, listen, start

class ReportFlow(Flow):
    @start()
    def pick_topic(self):
        return "battery recycling"

    @listen(pick_topic)
    def run_crew(self, topic):
        result = ResearchCrew().crew().kickoff(inputs={"topic": topic})
        return result.raw
```

## 85: What do or_ and and_ do in a listener?

They combine several trigger methods. `@listen(or_(a, b))` runs the listener when either `a` or `b` finishes. `@listen(and_(a, b))` runs it only after both have finished. Use them to join branches of a flow.

## 86: How does @persist help a flow?

`@persist` saves the flow state to storage after each step. If the process stops, you can resume the flow later by passing the saved state id in `kickoff(inputs={"id": ...})`. It helps with long jobs and with flows that wait for a person to reply. The default storage is SQLite.

## 87: What is @human_feedback used for in a flow?

It pauses the flow after a step and asks a person to review the result. You set a `message` that tells the reviewer what to check. The decorator returns a result object with the feedback text. Use it for approvals, such as checking a draft before it is sent.

## 88: What is the emit option in @human_feedback?

`emit` is a list of labels the reviewer can choose from, such as approved or rejected. The chosen label is used to route the flow, in the same way a `@router` label does. This lets a person make a branching choice without writing code.

## 89: How do you handle an error in a flow step?

You can wrap the work in a `try` and `except` block inside the method, then return a fallback value or a label that a later listener handles. You can also let the error bubble up and catch it around `kickoff()`. Put the handling close to the step that can fail, so the rest of the flow stays clear.

## 90: When should you use a flow instead of one crew with many tasks?

Use a flow when the app needs branching, loops, plain Python steps, database calls or several crews that depend on each other. Use one crew when the work is one goal with a fixed list of steps. A flow adds structure, so it is a good choice when the logic grows beyond a simple task list.

## 91: What is the risk of putting too much work in one agent?

The agent gets a long prompt, a long list of tools and a broad goal. Its answers become less consistent and it picks the wrong tool more often. Split the work into smaller roles with clear goals. Each agent should have a small set of tools that fit its job.

## 92: How do you make agent output consistent across runs?

Set a clear `expected_output`, lower the model temperature, use `output_pydantic` for structured data, and add a guardrail to check the format. Give examples in the task description when the format is unusual. Run the same input several times to see how much the output changes.

## 93: What is a guardrail function and what should it return?

A guardrail function takes the task output and returns a tuple. The first value is `True` when the output passes, and the second value is either the accepted output or an error message. When it fails, CrewAI sends the message back to the agent and retries. Keep the message specific, because the agent uses it to fix the output.

## 94: How do you limit the number of retries for a guardrail?

You set a retry limit on the task, so a bad output does not loop forever. When the limit is reached, the task fails and the error is reported. Set the limit low, such as two or three, and handle the failure in your code.

## 95: How do you run a crew from a web server such as FastAPI?

You put the `kickoff` call inside an async endpoint and use `akickoff()` so the server is not blocked. Long runs should be started as background jobs, with the request returning a job id. The client then checks the job status or receives the result through a callback.

## 96: Why should long crew runs not be tied to an HTTP request?

A crew can run for minutes and call many models. HTTP clients and load balancers time out after a much shorter period. Also, a retry of a dropped request would start the whole run again and double the cost. Run crews as jobs with a queue and store the result.

## 97: How do you keep API keys safe in a CrewAI project?

Load keys from environment variables or from a secrets manager. Keep a `.env` file out of git. Never print the `verbose` logs in a shared place, because they can show prompts and tool results with private data. Rotate keys if they show up in logs.

## 98: How do you choose between CrewAI and LangGraph for a project?

CrewAI is a good fit when you think in roles, tasks and teams of agents. LangGraph is a good fit when you want a graph of explicit states and edges with full control over each step. Both can be used together. Pick the one whose model matches how your team designs the workflow.

## 99: How do you compare the output quality of two models for the same crew?

Run the same set of inputs through the crew with each model, save the outputs, and score them against a rubric. Use a fixed set of at least twenty inputs, and keep the prompts the same. Record the token usage and the time, because cost and speed matter as much as quality.

## 100: What should you check before you deploy a crew to production?

Check the model costs and the token limits, set `max_iter` and `max_execution_time`, and run the crew on a test set with real inputs. Turn off `verbose` and log only what you need, keep keys in a secrets store, and add guardrails for the output format. Also set up alerts for failed runs and track the cost per run.

# Advanced Questions (101-150)

## 101: How does a crew run tasks internally in the sequential process?

The crew walks the task list in order. For each task it builds a prompt from the task description, the expected output, the context outputs and any recalled memory. It hands the prompt to the task's agent, which runs a loop of model calls and tool calls until it returns an answer or reaches `max_iter`. The output is stored, passed to the next task, and written to a file or parsed if you set those options.

## 102: What happens inside an agent's loop when it calls a tool?

The model returns a tool call with a name and arguments. CrewAI checks the name against the agent's tools, validates the arguments with the input schema, runs the tool, and adds the result to the conversation as a new message. The model then continues. If the arguments fail validation, the error is sent back so the model can correct the call.

## 103: Why does an agent sometimes call the same tool again and again?

The model may not trust the result, the tool may return an unclear message, or the description may not match what the model needs. Each repeat uses tokens and time. Fix it by making the tool output clear and specific, adding a stop condition in the task text, and lowering `max_iter` so the loop ends sooner.

## 104: How does the hierarchical process differ in its execution path?

The manager gets the goal and the list of agents and tasks. It creates delegation calls that send a sub task to a worker agent, then reads the worker's answer and decides the next step. The manager can also reject an answer and send it back. The path is decided at run time, so two runs can take different routes, and the cost is not fixed in advance.

## 105: What are the main sources of nondeterminism in a crew run?

The model is sampled, so the same prompt can get different text. Memory recall can change the prompt when the stored facts change. Parallel async tasks can finish in a different order. Tool results can change if the tool reads live data. Set temperature low, pin the model version, and make the tools return stable data when you need repeatable runs.

## 106: How would you design a crew to handle a large document that does not fit in one context window?

Split the document into sections in plain Python, then run a task per section that produces a short summary. A final task reads the summaries through `context` and writes the answer. For questions about specific facts, use knowledge with retrieval rather than sending the full text. This keeps each prompt small and the cost predictable.

## 107: What are the trade-offs between using knowledge and writing a retrieval tool yourself?

Knowledge is quick to set up and handles chunking and embedding for you. A custom retrieval tool gives you control over the index, the filters, the ranking and the update process. A custom tool is better for large or changing data, and for multi tenant data where access rules must be checked on each query. Knowledge is better for a small fixed set of documents.

## 108: How would you isolate data between two customers who use the same crew?

Use a separate memory scope or a separate storage path per customer, and pass the customer id as an input. Make sure tools that read data filter by the customer id on the server side, not in the prompt. Never trust the model to keep customers apart, because a prompt can be manipulated to ask for another customer's data.

## 109: How do you defend a crew against prompt injection from a web page or document?

Treat all retrieved text as untrusted data. Keep tools narrow, so a reader agent cannot send email or call a write API. Use guardrails to check outputs, and require a human review step before any action with side effects. Do not give one agent both the ability to read untrusted content and the ability to take powerful actions.

## 110: What security risk comes with giving an agent a code execution tool?

The model can produce code that reads files, sends data out or deletes data, based on text it has read. Run the code in a sandbox such as a container with no secrets, no network or a strict allowlist, and a time limit. Log each run. Use a code tool only when the task truly needs it.

## 111: How does CrewAI handle a tool that raises an exception?

The exception is caught, and its message is returned to the model as the tool result. This keeps the crew running and lets the agent recover. The downside is that a real bug can look like a normal answer if the message is vague. Log exceptions in your tool code, and raise errors with clear text.

## 112: How would you add retries with backoff to a tool that calls an external API?

Put the retry logic inside the tool function, not in the agent prompt. Use exponential backoff with a limit, and retry only on errors that can succeed later, such as timeouts or 429 responses. Return a clear message when all retries fail. This keeps the agent from spending model calls on network issues.

## 113: How do you control cost when many agents call models in parallel?

Set a budget per run, using token counts from `token_usage` and a stop rule when the total passes the limit. Use a cheaper model for simple roles, cap `max_iter`, and shorten the prompts. Put a global concurrency limit on the async runner so the provider's rate limits are not hit. Track cost per run in your metrics.

## 114: How would you scale a crew to thousands of jobs per hour?

Run each job as a message in a queue, with worker processes that call `akickoff()`. Store the results in a database keyed by job id. Set per provider rate limits in the workers, and use backoff on rate errors. Keep the crew definitions in memory per worker to avoid reloading them for each job.

## 115: How does memory affect latency for each task?

Before each task, CrewAI searches the memory store and adds the matches to the prompt. That search and the extra tokens add time and cost. After each task, fact extraction runs another model call. For short tasks, the overhead can be larger than the work. Turn memory off for tasks that do not need it, or give them a scoped memory.

## 116: How would you test a flow that depends on a crew?

Test the flow logic with the crew replaced by a stub that returns fixed outputs, so the routing and state changes are checked quickly. Test the crew separately with a fixed input set and a model mock or a recorded response. Add a small number of end to end tests that use the real model, and run them on a schedule instead of on every commit.

## 117: How do you make a flow resumable after a crash?

Use `@persist` so the state is saved after each step, and store the flow id. On restart, call `kickoff(inputs={"id": ...})` with the saved id, and the flow resumes from the saved state. Make each step safe to run twice, because a step that finished but did not save can run again. Use idempotency keys for side effects such as sending email.

## 118: What is the risk of a step with side effects in a flow that can resume?

A resumed flow can rerun a step that already sent an email, charged a card or wrote a row. The fix is to record that the side effect happened, in the same transaction as the state change when possible, and to check that record before running the step again. Keep side effects in small steps that you can guard.

## 119: How would you route a flow based on a score from an LLM?

Write a `@router` method that calls a crew or a small agent to return a score, then compares the score to thresholds and returns a label such as `accept`, `revise` or `reject`. Keep the thresholds in plain Python so they are easy to test. Store the score in the flow state so later steps and logs can use it.

## 120: How would you run a flow that loops until a draft is good enough?

Write a router that returns a `revise` label to send the flow back to the draft step, and a `done` label to go on. Put a counter in the state and stop after a maximum number of loops. Without a limit, a model that never reaches the bar will loop forever and spend the budget.

## 121: How does the or_ join differ from running steps in sequence?

`or_` lets the listener run as soon as any one trigger finishes, so a fast branch can start the next step while a slow branch is still running. `and_` waits for all branches to finish. Sequence is simpler, but it hides parallel work, so joins are the tool to use when branches are independent.

## 122: How do you structure a large project that has many crews and flows?

Keep each crew in its own module with its YAML config next to it. Put shared tools in a separate package, and keep the flow orchestration in one place. Give the state a single model file that every flow imports. Write small tests for each tool and each crew, and keep the entry points thin.

## 123: How do you version prompts and crew definitions?

Keep the YAML config files and the task text in git, and tag releases. Store the model name and the settings with each run in the logs, so you can tell which version produced a result. For evaluation, keep a fixed test set and compare the outputs of two versions before you ship the new one.

## 124: How would you evaluate the quality of a crew's output?

Write a rubric with clear checks, such as the answer uses the right facts, follows the format, and cites sources. Score each run by hand for a small set, then use an LLM judge or simple code checks for the rest. Track the scores over time, and look at the failures instead of only the average.

## 125: What is a good way to find which agent in a crew caused a bad final answer?

Read `tasks_output` and the verbose trace for each task in order. Find the first task whose output is wrong, because the later tasks build on it. Replay from that task with `crewai replay` after you change the prompt or the tools. Write down the cause, so the same mistake is caught by a test next time.

## 126: How would you add a human approval step before an agent sends an email?

Put the send action in a separate flow step after a `@human_feedback` step. The reviewer sees the draft and chooses an approved or rejected label. Only the approved branch calls the send tool. Keep the send tool out of every agent that writes drafts, so no draft can be sent by accident.

## 127: What does kickoff_for_each do to shared state between runs?

Each item runs as a separate execution, so the inputs for one item do not leak into the next. But anything you keep in module level variables or in a shared memory scope is shared. Use fresh objects per run, and scope the memory to the item id if the facts should not carry over.

## 128: How would you migrate a project from an older crew style to the flow based style?

Move the single crew call into a `@start` method, keep the crew code as it is, and add the state model. Then add listeners for the steps that come before and after the crew. Test each step with the same inputs and compare the outputs. Move one step at a time and keep the old entry point until the new one matches.

## 129: What are the main risks of a long chain of agents?

Each step adds errors, and the errors can grow. The later agents trust the earlier output, so a wrong fact can spread. The prompts also grow with each step. Keep the chain short, check each output with a guardrail or a test, and pass only the fields the next step needs instead of the full text.

## 130: How do you decide between context and memory for passing information?

Use `context` for data that the next task must read in this run, because it is explicit and easy to trace. Use memory for facts that should carry over to later runs or to other crews. Context is predictable. Memory is fuzzy, because recall depends on the search and the embedder.

## 131: How would you recover when the model provider has an outage in the middle of a crew run?

Catch the provider error at the flow or job level, and retry the job with backoff. Use `@persist` or stored task outputs so finished tasks are not run again. If the provider stays down, switch to a fallback model for the remaining tasks if the outputs are still acceptable. Record the switch, so the results can be reviewed.

## 132: What does the planning_llm setting trade off against the main LLM?

It lets you use a strong model for planning and a cheaper one for execution, or the reverse. A good plan can reduce the number of wasted steps in the run. The cost is one more model call set before the run. Test both settings on your own tasks, because the benefit depends on how hard the goal is.

## 133: How do you limit the damage of a runaway agent that keeps spending tokens?

Set `max_iter` and `max_execution_time` on each agent, a budget check in your code that stops the run, and a limit on the number of tool calls per task. Watch the token counts while the job runs and cancel the job when the budget is reached. Alert when a run goes over the normal range.

## 134: How do you use the tracing setting on a crew in a team setting?

Tracing records the run steps, the prompts, the tool calls and the outputs, so you can see what happened. Set it on for staging and for sampled production runs, and check that the trace data does not hold secrets or personal data before you send it to an external service. Turn it off when the data is sensitive and you have no approved place to store it.

## 135: What is the difference between a crew level guardrail and a flow level check?

A task guardrail checks one task's output and can make the agent retry that task. A flow level check runs between steps and can route the flow to another branch or stop it. Use task guardrails for format and quality of each answer, and flow checks for business rules such as a budget limit or a required approval.

## 136: How would you design a support assistant that answers from a company policy handbook?

Load the handbook as knowledge with chunks that follow section headings, give the answering agent a tool that returns the source section, and require the answer to quote the section id. Add a guardrail that rejects answers with no source. Route questions that the handbook does not cover to a human through a flow branch.

## 137: What are the trade-offs of running a crew inside a serverless function?

Serverless functions have time limits and cold starts, and a crew can run longer than the limit. The fix is to run the crew in a queue worker or a container job, and use the function only to start the job and return the id. Watch the memory size, because the embedding and vector store libraries need room.

## 138: How do you keep the vector store from growing without limit?

Store only facts that help later runs, and set a retention rule that removes old entries. Use a scope per user or per project, and delete the scope when the data is no longer needed. Check the store size as part of your monitoring, because search slows down as the store grows.

## 139: How would you approach the cold start time of a crew with heavy dependencies?

Import the heavy packages only in the worker that runs the crew, not in the web server. Keep the worker warm so the crew objects are created once. Load knowledge indexes at start, not per request. Measure the time for each phase before you change the code.

## 140: What is the effect of async_execution on the order of outputs?

Async tasks can finish in any order, and the crew waits for them only when a later task needs their output or when the crew ends. The `tasks_output` list keeps the order of the task list, not the order of completion. Do not assume a task that is async is done when the next one starts, unless the next task lists it in `context`.

## 141: Why might two parallel tasks write to the same output file?

If you set the same `output_file` on two async tasks, the last write wins and the first output is lost. Give each task its own file name, and combine them in a final task. Check file paths in code review, because the mistake is easy to miss.

## 142: How do you test a custom tool that calls a real API?

Separate the call from the logic. Write the parsing and validation as plain Python functions and test them with fixed inputs. Test the HTTP call with a mock or a recorded response. Use a small live test that runs on a schedule, with a separate test key and rate limits, so the tests do not burn budget.

## 143: What is the danger of giving an agent a tool that accepts a free form SQL string?

The model can write queries that read or change data beyond what the user should see. Prompt injection can make it run harmful queries. Use a tool that takes structured parameters and builds the query with a fixed set of allowed filters, and run the query with a read only database user.

## 144: How would you handle a task that must return a result within two seconds?

A multi agent crew is unlikely to meet that limit with real model calls. Use a single model call with a cached answer for the common cases, and use the crew for the slow, deep path. Return the fast answer first and send the detailed result later through a job or a stream.

## 145: How do you decide the number of agents in a crew?

Start with the smallest number that gives clear roles. Each agent adds prompt size, cost and chances of error, but each role can also reduce the load of the others. Add an agent only when a role has a distinct goal, tools and checks that you can test on their own.

## 146: How would you design a crew that uses both a fast model and a slow, careful model?

Use the fast model for extraction, classification and simple rewriting. Use the slow model for reasoning, planning and final review. Route between them in a flow, with a router that sends hard cases to the careful model based on a cheap check. Measure the accuracy and cost of each route on the same test set.

## 147: What do you check when a crew gives different answers on the same input?

Check the temperature setting, whether memory added new facts between runs, whether the tools return live data that changed, and whether the task text has room for interpretation. Pin the model version and the seed where the provider supports one. Compare the traces of the two runs to find the first place they differ.

## 148: What are the main limits of using CrewAI for a long running background system?

Crews run inside your process, so a crash loses unfinished work unless you use persistence. Model calls and tool calls have their own timeouts and rate limits, which you must manage. Logs and traces can grow fast. Plan for a queue, persisted state, monitoring and retention from the start, and treat the framework as one part of the system.

## 149: How would you explain to a manager when to use CrewAI and when to use a simple model call?

Use a simple model call when one prompt and one answer are enough, because it is cheaper, faster and easier to test. Use CrewAI when the work needs several steps, different tools, review or branching, and when the roles help the team reason about the work. Start with the simple version, and move to a crew only when the simple version fails on real inputs.

## 150: What would you check first when you inherit an existing CrewAI project?

Read the entry point and the flow or crew definitions, then check the pinned version in `pyproject.toml` and the lock file. Review the tools for side effects and the places where secrets are read. Run the test set and record the cost and latency per run. Read the logs of a few recent runs to see the common failures before you change anything.
