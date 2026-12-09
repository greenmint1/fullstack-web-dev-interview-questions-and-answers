# Multi-Agent Orchestration Interview Questions and Answers

_Last updated: December 9, 2026_

150 multi-agent orchestration interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers are not tied to one framework version. The ideas (supervisors, swarms, handoffs, shared state, routing and stop rules) apply across tools. Code examples use plain JavaScript with a generic `callModel` helper, plus the OpenAI Agents SDK for JavaScript (`@openai/agents`), LangGraph.js (`@langchain/langgraph`) and the Vercel AI SDK where they fit. Package names and option names change often, so check the install docs for the version you use before you copy any code.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is multi-agent orchestration?](#1-what-is-multi-agent-orchestration)
- [2: Why would you use more than one agent instead of one large prompt?](#2-why-would-you-use-more-than-one-agent-instead-of-one-large-prompt)
- [3: What is an orchestrator?](#3-what-is-an-orchestrator)
- [4: What is a worker agent?](#4-what-is-a-worker-agent)
- [5: What does a supervisor agent do?](#5-what-does-a-supervisor-agent-do)
- [6: What is a swarm of agents?](#6-what-is-a-swarm-of-agents)
- [7: What is the difference between a supervisor and a swarm?](#7-what-is-the-difference-between-a-supervisor-and-a-swarm)
- [8: What is a handoff?](#8-what-is-a-handoff)
- [9: What is the difference between a handoff and calling an agent as a tool?](#9-what-is-the-difference-between-a-handoff-and-calling-an-agent-as-a-tool)
- [10: What information does a handoff pass to the next agent?](#10-what-information-does-a-handoff-pass-to-the-next-agent)
- [11: What is shared state in a multi-agent run?](#11-what-is-shared-state-in-a-multi-agent-run)
- [12: What is a message between agents?](#12-what-is-a-message-between-agents)
- [13: What does it mean that a worker agent is stateless?](#13-what-does-it-mean-that-a-worker-agent-is-stateless)
- [14: What is a routing decision?](#14-what-is-a-routing-decision)
- [15: How does a supervisor choose which worker runs next?](#15-how-does-a-supervisor-choose-which-worker-runs-next)
- [16: What is a termination condition?](#16-what-is-a-termination-condition)
- [17: Why do multi-agent runs need a step limit?](#17-why-do-multi-agent-runs-need-a-step-limit)
- [18: What is a hub-and-spoke topology?](#18-what-is-a-hub-and-spoke-topology)
- [19: What is a sequential pipeline of agents?](#19-what-is-a-sequential-pipeline-of-agents)
- [20: What is fan-out and fan-in?](#20-what-is-fan-out-and-fan-in)
- [21: What is a role in a multi-agent system?](#21-what-is-a-role-in-a-multi-agent-system)
- [22: Why does each agent need its own system prompt?](#22-why-does-each-agent-need-its-own-system-prompt)
- [23: What is the difference between a tool-using agent and a reasoning-only agent?](#23-what-is-the-difference-between-a-tool-using-agent-and-a-reasoning-only-agent)
- [24: What is the scope of an agent?](#24-what-is-the-scope-of-an-agent)
- [25: What does a trace of a multi-agent run show?](#25-what-does-a-trace-of-a-multi-agent-run-show)
- [26: Why does the context window matter in multi-agent systems?](#26-why-does-the-context-window-matter-in-multi-agent-systems)
- [27: Why can a multi-agent system cost more than a single agent?](#27-why-can-a-multi-agent-system-cost-more-than-a-single-agent)
- [28: What is a handoff loop?](#28-what-is-a-handoff-loop)
- [29: What is a manager agent?](#29-what-is-a-manager-agent)
- [30: Why does the name of an agent matter?](#30-why-does-the-name-of-an-agent-matter)
- [31: What is a node and an edge in an agent graph?](#31-what-is-a-node-and-an-edge-in-an-agent-graph)
- [32: What is a conditional edge?](#32-what-is-a-conditional-edge)
- [33: What does the description of an agent do in routing?](#33-what-does-the-description-of-an-agent-do-in-routing)
- [34: What does it mean for a supervisor to delegate?](#34-what-does-it-mean-for-a-supervisor-to-delegate)
- [35: What is the final answer in a multi-agent run?](#35-what-is-the-final-answer-in-a-multi-agent-run)
- [36: What is the difference between parallel and sequential agent execution?](#36-what-is-the-difference-between-parallel-and-sequential-agent-execution)
- [37: What is a fallback agent?](#37-what-is-a-fallback-agent)
- [38: Walk through a typical supervisor run.](#38-walk-through-a-typical-supervisor-run)
- [39: What is structured output in an agent?](#39-what-is-structured-output-in-an-agent)
- [40: Why would you log each agent step?](#40-why-would-you-log-each-agent-step)
- [41: What is a retry in an agent step?](#41-what-is-a-retry-in-an-agent-step)
- [42: What is a timeout for an agent?](#42-what-is-a-timeout-for-an-agent)
- [43: What is the difference between an agent and a tool in orchestration?](#43-what-is-the-difference-between-an-agent-and-a-tool-in-orchestration)
- [44: What is context isolation between agents?](#44-what-is-context-isolation-between-agents)
- [45: What is a plan in a multi-agent system?](#45-what-is-a-plan-in-a-multi-agent-system)
- [46: What is a checkpoint?](#46-what-is-a-checkpoint)
- [47: What is a human-in-the-loop step?](#47-what-is-a-human-in-the-loop-step)
- [48: What is a shared scratchpad?](#48-what-is-a-shared-scratchpad)
- [49: What does context isolation protect against?](#49-what-does-context-isolation-protect-against)
- [50: When should you not use multiple agents?](#50-when-should-you-not-use-multiple-agents)

### Moderate Questions (51-100)

- [51: How do you write a supervisor loop in plain JavaScript?](#51-how-do-you-write-a-supervisor-loop-in-plain-javascript)
- [52: How do you build a handoff between agents in plain JavaScript?](#52-how-do-you-build-a-handoff-between-agents-in-plain-javascript)
- [53: How do you set up handoffs with the OpenAI Agents SDK for JavaScript?](#53-how-do-you-set-up-handoffs-with-the-openai-agents-sdk-for-javascript)
- [54: How do you do a supervisor handoff in LangGraph.js with Command?](#54-how-do-you-do-a-supervisor-handoff-in-langgraphjs-with-command)
- [55: What does createSupervisor from @langchain/langgraph-supervisor do?](#55-what-does-createsupervisor-from-langchainlanggraph-supervisor-do)
- [56: How should you describe workers to a supervisor?](#56-how-should-you-describe-workers-to-a-supervisor)
- [57: How do you make a router return a choice you can trust?](#57-how-do-you-make-a-router-return-a-choice-you-can-trust)
- [58: How do you limit the history a receiving agent sees?](#58-how-do-you-limit-the-history-a-receiving-agent-sees)
- [59: How do you pass only a summary between agents?](#59-how-do-you-pass-only-a-summary-between-agents)
- [60: How do you keep shared state typed and safe?](#60-how-do-you-keep-shared-state-typed-and-safe)
- [61: How do you handle a worker that returns an error?](#61-how-do-you-handle-a-worker-that-returns-an-error)
- [62: How do you set a maximum step count?](#62-how-do-you-set-a-maximum-step-count)
- [63: How do you detect a handoff ping-pong?](#63-how-do-you-detect-a-handoff-ping-pong)
- [64: How do you run worker agents in parallel?](#64-how-do-you-run-worker-agents-in-parallel)
- [65: How do you merge results from parallel agents?](#65-how-do-you-merge-results-from-parallel-agents)
- [66: How do you stream progress from agents to a user interface?](#66-how-do-you-stream-progress-from-agents-to-a-user-interface)
- [67: How do you save orchestration state so a run survives a restart?](#67-how-do-you-save-orchestration-state-so-a-run-survives-a-restart)
- [68: How do you resume a run after a human approves it?](#68-how-do-you-resume-a-run-after-a-human-approves-it)
- [69: How do you add approval before a risky tool call?](#69-how-do-you-add-approval-before-a-risky-tool-call)
- [70: How do you give each agent only the tools it needs?](#70-how-do-you-give-each-agent-only-the-tools-it-needs)
- [71: How do you pass the user identity to each agent?](#71-how-do-you-pass-the-user-identity-to-each-agent)
- [72: How do you test routing decisions?](#72-how-do-you-test-routing-decisions)
- [73: How do you evaluate a multi-agent system end to end?](#73-how-do-you-evaluate-a-multi-agent-system-end-to-end)
- [74: How do you trace a run across several agents?](#74-how-do-you-trace-a-run-across-several-agents)
- [75: How do you set timeouts on worker calls?](#75-how-do-you-set-timeouts-on-worker-calls)
- [76: How do you retry one failed worker without restarting the run?](#76-how-do-you-retry-one-failed-worker-without-restarting-the-run)
- [77: How do you choose a model for each agent?](#77-how-do-you-choose-a-model-for-each-agent)
- [78: How do you control the cost of a multi-agent run?](#78-how-do-you-control-the-cost-of-a-multi-agent-run)
- [79: How do you find an agent that is never picked?](#79-how-do-you-find-an-agent-that-is-never-picked)
- [80: What do you do when the supervisor keeps sending work to the same worker?](#80-what-do-you-do-when-the-supervisor-keeps-sending-work-to-the-same-worker)
- [81: What is plan-then-execute?](#81-what-is-plan-then-execute)
- [82: How does a planner split a task into subtasks?](#82-how-does-a-planner-split-a-task-into-subtasks)
- [83: How do you merge partial answers into one final answer?](#83-how-do-you-merge-partial-answers-into-one-final-answer)
- [84: How does a reviewer or critic agent help?](#84-how-does-a-reviewer-or-critic-agent-help)
- [85: How do you use agents as tools with the Vercel AI SDK?](#85-how-do-you-use-agents-as-tools-with-the-vercel-ai-sdk)
- [86: How do subagents work in the Claude Agent SDK?](#86-how-do-subagents-work-in-the-claude-agent-sdk)
- [87: How do you pass large files between agents?](#87-how-do-you-pass-large-files-between-agents)
- [88: How do you handle two agents that disagree?](#88-how-do-you-handle-two-agents-that-disagree)
- [89: How do you keep agent prompts short when there are many agents?](#89-how-do-you-keep-agent-prompts-short-when-there-are-many-agents)
- [90: How do you make an agent follow its handoff instructions?](#90-how-do-you-make-an-agent-follow-its-handoff-instructions)
- [91: How do you version agent prompts?](#91-how-do-you-version-agent-prompts)
- [92: How do you test a handoff when the model is not deterministic?](#92-how-do-you-test-a-handoff-when-the-model-is-not-deterministic)
- [93: How do you add a fallback when the primary agent fails?](#93-how-do-you-add-a-fallback-when-the-primary-agent-fails)
- [94: Should the supervisor pass the full history or a task brief?](#94-should-the-supervisor-pass-the-full-history-or-a-task-brief)
- [95: How do you manage the context window when a run gets long?](#95-how-do-you-manage-the-context-window-when-a-run-gets-long)
- [96: How do you add a guardrail agent?](#96-how-do-you-add-a-guardrail-agent)
- [97: How do you fan out over a list of items?](#97-how-do-you-fan-out-over-a-list-of-items)
- [98: How do you cancel a multi-agent run?](#98-how-do-you-cancel-a-multi-agent-run)
- [99: How do you handle rate limits when many agents call the model?](#99-how-do-you-handle-rate-limits-when-many-agents-call-the-model)
- [100: How do you choose between a supervisor, a swarm and a single agent with tools?](#100-how-do-you-choose-between-a-supervisor-a-swarm-and-a-single-agent-with-tools)

### Advanced Questions (101-150)

- [101: How do supervisor and swarm designs differ in latency and token cost?](#101-how-do-supervisor-and-swarm-designs-differ-in-latency-and-token-cost)
- [102: What are the failure modes of a single supervisor?](#102-what-are-the-failure-modes-of-a-single-supervisor)
- [103: How do you design the state schema for a multi-agent graph?](#103-how-do-you-design-the-state-schema-for-a-multi-agent-graph)
- [104: What happens when two parallel agents write the same state key?](#104-what-happens-when-two-parallel-agents-write-the-same-state-key)
- [105: How do you avoid repeating side effects when a step is retried?](#105-how-do-you-avoid-repeating-side-effects-when-a-step-is-retried)
- [106: How should idempotency keys be built for worker tools?](#106-how-should-idempotency-keys-be-built-for-worker-tools)
- [107: What does a checkpoint save, and what does it not save?](#107-what-does-a-checkpoint-save-and-what-does-it-not-save)
- [108: How do you run a workflow that takes hours or days?](#108-how-do-you-run-a-workflow-that-takes-hours-or-days)
- [109: How would you build a durable queue for handoffs?](#109-how-would-you-build-a-durable-queue-for-handoffs)
- [110: How do permissions move through a handoff?](#110-how-do-permissions-move-through-a-handoff)
- [111: What is prompt injection across agents, and how do you contain it?](#111-what-is-prompt-injection-across-agents-and-how-do-you-contain-it)
- [112: How do you stop a worker's output from steering the supervisor?](#112-how-do-you-stop-a-workers-output-from-steering-the-supervisor)
- [113: How do you isolate memory between agents with different access?](#113-how-do-you-isolate-memory-between-agents-with-different-access)
- [114: How do you prevent infinite loops in a formal way?](#114-how-do-you-prevent-infinite-loops-in-a-formal-way)
- [115: How do you apply backpressure when fan-out is large?](#115-how-do-you-apply-backpressure-when-fan-out-is-large)
- [116: How do you schedule agents with priorities and deadlines?](#116-how-do-you-schedule-agents-with-priorities-and-deadlines)
- [117: How do you measure the cost of orchestration against the quality gained?](#117-how-do-you-measure-the-cost-of-orchestration-against-the-quality-gained)
- [118: How do you evaluate routing accuracy at scale?](#118-how-do-you-evaluate-routing-accuracy-at-scale)
- [119: How would you design a multi-agent code review system?](#119-how-would-you-design-a-multi-agent-code-review-system)
- [120: How would you design a customer support swarm with human escalation?](#120-how-would-you-design-a-customer-support-swarm-with-human-escalation)
- [121: How would you design a research agent with parallel search workers?](#121-how-would-you-design-a-research-agent-with-parallel-search-workers)
- [122: How do you move a supervisor design to a swarm?](#122-how-do-you-move-a-supervisor-design-to-a-swarm)
- [123: How do you version the contract between agents?](#123-how-do-you-version-the-contract-between-agents)
- [124: How do you handle partial failure in a fan-out?](#124-how-do-you-handle-partial-failure-in-a-fan-out)
- [125: How do you handle a failure after side effects were already made?](#125-how-do-you-handle-a-failure-after-side-effects-were-already-made)
- [126: How do interrupts and checkpoints work together for review?](#126-how-do-interrupts-and-checkpoints-work-together-for-review)
- [127: What belongs in shared state, and what stays in private agent memory?](#127-what-belongs-in-shared-state-and-what-stays-in-private-agent-memory)
- [128: How do you compact context across many handoffs?](#128-how-do-you-compact-context-across-many-handoffs)
- [129: How do you run agents across network services?](#129-how-do-you-run-agents-across-network-services)
- [130: How do you attribute token usage and cost to each agent?](#130-how-do-you-attribute-token-usage-and-cost-to-each-agent)
- [131: What concurrency problems happen when agents edit the same resource?](#131-what-concurrency-problems-happen-when-agents-edit-the-same-resource)
- [132: How do you stop agent roles from drifting over time?](#132-how-do-you-stop-agent-roles-from-drifting-over-time)
- [133: How do you keep routing stable when a model version changes?](#133-how-do-you-keep-routing-stable-when-a-model-version-changes)
- [134: How do you replay a multi-agent run for debugging?](#134-how-do-you-replay-a-multi-agent-run-for-debugging)
- [135: What is the principle of least agency for worker agents?](#135-what-is-the-principle-of-least-agency-for-worker-agents)
- [136: How do you propagate a deadline through all agents?](#136-how-do-you-propagate-a-deadline-through-all-agents)
- [137: When is a hierarchical supervisor tree worth it?](#137-when-is-a-hierarchical-supervisor-tree-worth-it)
- [138: When does a debate or consensus pattern pay off?](#138-when-does-a-debate-or-consensus-pattern-pay-off)
- [139: How do you detect an agent that is confidently wrong?](#139-how-do-you-detect-an-agent-that-is-confidently-wrong)
- [140: How do you cache worker results across runs safely?](#140-how-do-you-cache-worker-results-across-runs-safely)
- [141: How do you validate handoff payloads?](#141-how-do-you-validate-handoff-payloads)
- [142: How do you keep orchestration code testable when the model is mocked?](#142-how-do-you-keep-orchestration-code-testable-when-the-model-is-mocked)
- [143: What is the blast radius of one bad agent, and how do you limit it?](#143-what-is-the-blast-radius-of-one-bad-agent-and-how-do-you-limit-it)
- [144: How do you roll out a new agent in a live system?](#144-how-do-you-roll-out-a-new-agent-in-a-live-system)
- [145: How do you handle user interruptions during a run?](#145-how-do-you-handle-user-interruptions-during-a-run)
- [146: How do you audit who decided what in a multi-agent run?](#146-how-do-you-audit-who-decided-what-in-a-multi-agent-run)
- [147: How do you choose between a framework and a custom orchestrator?](#147-how-do-you-choose-between-a-framework-and-a-custom-orchestrator)
- [148: How do you stream output from nested agents in order?](#148-how-do-you-stream-output-from-nested-agents-in-order)
- [149: What limits a single supervisor process, and how do you scale it?](#149-what-limits-a-single-supervisor-process-and-how-do-you-scale-it)
- [150: A multi-agent run costs ten times more than expected. How do you find out why?](#150-a-multi-agent-run-costs-ten-times-more-than-expected-how-do-you-find-out-why)

---

# Easy Questions (1-50)

## 1: What is multi-agent orchestration?

Multi-agent orchestration is the way several AI agents work on one task together. Each agent has its own role, prompt and tools. An orchestration layer decides which agent runs, what it gets as input, what it returns, and when the whole run stops.

## 2: Why would you use more than one agent instead of one large prompt?

A single agent with many tools and a long prompt gets harder to steer as the list grows. Splitting the work into specialists lets each agent have a short prompt, a small set of tools and a clear job. This often makes results easier to test and debug. The cost is more model calls, more latency and more places where things can go wrong.

## 3: What is an orchestrator?

An orchestrator is the code or agent that controls the flow of a multi-agent run. It picks the next agent, passes the right context, collects the results and decides when to finish. The orchestrator can be plain code with a loop, a graph runtime, or a model that makes routing decisions.

## 4: What is a worker agent?

A worker agent does one kind of job, such as searching the web, writing SQL or checking a refund policy. It receives a task from the orchestrator, does the work with its own tools and returns a result. Workers usually do not talk to the user directly.

## 5: What does a supervisor agent do?

A supervisor agent receives the user request, decides which worker should handle each part, and reads the results. When the work is done it writes the final answer or hands back to the caller. In most supervisor designs the workers report back to the supervisor, and the supervisor is the only agent that decides what happens next.

## 6: What is a swarm of agents?

A swarm is a group of agents with no central boss. Each agent can hand the conversation to another agent when it decides the other agent is a better fit. The active agent changes over time, and the last agent in the chain often talks to the user. The term is used by OpenAI's experimental Swarm project and by many framework guides that copy its style.

## 7: What is the difference between a supervisor and a swarm?

In a supervisor design, one agent sits in the middle and every worker reports back to it. In a swarm, control moves directly from one agent to the next through handoffs, and no agent is in charge of the whole run. A supervisor is easier to control and to log. A swarm needs fewer extra model calls and can feel more natural in chat, but it is harder to follow.

## 8: What is a handoff?

A handoff is when one agent passes control of the task, and often the conversation, to another agent. After the handoff, the receiving agent answers or continues the work. Handoffs are usually triggered by a tool call that the model makes, such as `transfer_to_billing`.

## 9: What is the difference between a handoff and calling an agent as a tool?

With a handoff, control moves to the other agent, and that agent produces the next reply. With an agent-as-a-tool call, the caller stays in charge. It sends a request to the other agent, gets a result back as a tool output, and then writes its own answer. Handoffs suit a specialist that should own the next turn. Agent-as-a-tool suits a main agent that needs help but must keep the final say.

## 10: What information does a handoff pass to the next agent?

By default, the receiving agent gets the conversation so far, including earlier messages and tool results. Many systems also pass a short summary, a task brief or a typed object with the fields the next agent needs. Passing less is cheaper and keeps the next agent focused. Passing more keeps context but uses more tokens and can confuse the model.

## 11: What is shared state in a multi-agent run?

Shared state is a data object that all agents in a run can read and update. It can hold things like the user ID, the current plan, the list of completed steps and the draft answer. Good shared state is typed and small. Agents should write to it in known ways so one agent does not overwrite another agent's work by accident.

## 12: What is a message between agents?

A message between agents is a piece of text or structured data that one agent sends to another. It can be a task request, a result, a question or an error. Messages are often stored in a list that the orchestrator keeps, so each step can be replayed and inspected later.

## 13: What does it mean that a worker agent is stateless?

A stateless worker does not keep memory between calls. Each time it runs, it gets everything it needs in its input: the task, the relevant context and its tools. This makes workers easier to scale, retry and replace. Any memory that must last across runs is kept in a store that the orchestrator or a database manages.

## 14: What is a routing decision?

A routing decision is the choice of which agent or path should run next. It can be made by code (for example, a switch on the task type), by a model (the supervisor reads the request and picks a worker) or by a rules engine. Routing is the most common place where multi-agent systems go wrong, so it is worth testing on its own.

## 15: How does a supervisor choose which worker runs next?

The supervisor usually gets a list of workers with short descriptions. It then sees the task and the results so far, and returns a choice, often as a tool call or as structured output with a field such as `next`. The orchestrator checks that the choice is valid before it runs the worker. If the choice is not in the list, the run should stop or fall back to a default.

## 16: What is a termination condition?

A termination condition is the rule that ends a multi-agent run. It can be a final answer produced by the supervisor, a special value such as `FINISH`, a maximum number of steps, a timeout or a budget limit. Without a clear termination rule, agents can keep handing work back and forth forever.

## 17: Why do multi-agent runs need a step limit?

Agents can loop. Two agents can hand the same task back and forth, or a supervisor can keep calling the same worker when the worker never gives a useful answer. A step limit caps the damage. When the limit is hit, the run should stop with a clear status, such as a partial result or an error the caller can show.

## 18: What is a hub-and-spoke topology?

In a hub-and-spoke topology, one central agent (the hub) connects to several workers (the spokes). All messages go through the hub. This is the same shape as a supervisor design. It is easy to log and control, but the hub can become a bottleneck and a single point of failure.

## 19: What is a sequential pipeline of agents?

A sequential pipeline runs agents one after another, where each agent's output is the next agent's input. For example, a research agent gathers facts, a writer agent drafts text and an editor agent checks it. Pipelines are simple to reason about and test. They are slower than parallel designs because each step waits for the one before it.

## 20: What is fan-out and fan-in?

Fan-out means splitting one task into several parts and running agents on those parts at the same time. Fan-in means collecting the results from all those parallel agents and merging them into one result. The merge step is where you handle missing results, duplicates and conflicts.

## 21: What is a role in a multi-agent system?

A role is the job an agent is meant to do, such as researcher, reviewer, coder or billing specialist. The role is usually set in the agent's system prompt and in its list of tools. Clear roles help the supervisor choose well and stop agents from doing each other's work.

## 22: Why does each agent need its own system prompt?

Each agent needs instructions that match its job, its tools and its limits. A shared prompt for all agents makes them act alike and blurs their roles. Separate prompts also make it easier to change one agent without affecting the others, and to test each agent on its own.

## 23: What is the difference between a tool-using agent and a reasoning-only agent?

A tool-using agent can call functions, such as a search API, a database query or an HTTP request. A reasoning-only agent only reads text and writes text. Reasoning-only agents are useful for planning, reviewing or summarizing. Tool-using agents are needed when the task must act on the outside world or read live data.

## 24: What is the scope of an agent?

The scope of an agent is the set of tasks it is allowed to do and the data it is allowed to read or change. A narrow scope makes the agent safer and easier to test. Scope is set by the agent's prompt, its tools and the permissions those tools use.

## 25: What does a trace of a multi-agent run show?

A trace records each step of the run: which agent ran, the input and output of each model call, each tool call with its arguments and result, each handoff or routing decision, and the timing and token counts. Tracing tools let you see why a run went the wrong way. Without traces, multi-agent bugs are very hard to find.

## 26: Why does the context window matter in multi-agent systems?

Every agent has its own context window. If the orchestrator passes the full history to every worker, the window fills up fast, and costs and latency grow with each handoff. The window also limits how much each agent can read at once. This is why many systems pass short task briefs instead of full transcripts.

## 27: Why can a multi-agent system cost more than a single agent?

Each agent call is a model call with its own input and output tokens. A supervisor adds routing calls on top of the worker calls. Handoffs can repeat context, and retries and loops add more calls. A multi-agent design can easily use several times the tokens of a single agent for the same task.

## 28: What is a handoff loop?

A handoff loop happens when agent A hands the task to agent B, and B hands it back to A, over and over. It often happens when the two agents' descriptions overlap, or when neither agent is sure who owns a case. Limits on the number of handoffs and a rule for the final owner help stop it.

## 29: What is a manager agent?

A manager agent is another name for the supervisor in many frameworks. It owns the plan, calls the workers and decides when the task is done. Some systems use a manager that only plans, and a separate orchestrator that runs the steps.

## 30: Why does the name of an agent matter?

The name is often shown to the model in the routing list and in logs. A vague name such as `agent2` makes routing harder and logs hard to read. Good names describe the job, such as `refund_agent` or `sql_writer`. Use the same names in code, traces and prompts so they match.

## 31: What is a node and an edge in an agent graph?

In graph-based frameworks such as LangGraph.js, a node is a step in the workflow. A node can be a model call, a tool call or a plain function. An edge connects one node to the next. A conditional edge chooses the next node based on the current state, which is how routing works in a graph.

## 32: What is a conditional edge?

A conditional edge is an edge whose target depends on the state at run time. A function reads the state and returns the name of the next node. For example, if the reviewer marked the draft as approved, the edge goes to `publish`, otherwise it goes back to `writer`. Conditional edges are the building block for loops and branches in agent graphs.

## 33: What does the description of an agent do in routing?

When a supervisor or swarm picks an agent, it often reads a short description. The description should say what the agent does and when to use it. It is part of the prompt, so a bad description leads to bad routing. Keep descriptions short, specific and free of promises the agent cannot keep.

## 34: What does it mean for a supervisor to delegate?

Delegation means the supervisor gives a piece of the task to a worker with a clear brief, and then waits for the result. The supervisor does not do the worker's job. Good delegation includes the goal, the inputs, the expected output format and any limits.

## 35: What is the final answer in a multi-agent run?

The final answer is the output the user sees when the run ends. In a supervisor design, the supervisor usually writes it using the worker results. In a swarm, the last agent in the chain writes it. Some systems add a separate step that checks the final answer against the original request before it is sent.

## 36: What is the difference between parallel and sequential agent execution?

Sequential execution runs one agent after another. Each agent can use the previous result. Parallel execution runs several agents at the same time, which is faster but only works when the tasks do not depend on each other. Parallel runs need a merge step and careful handling of shared state.

## 37: What is a fallback agent?

A fallback agent is a backup that runs when the main agent fails, times out or gives a result that does not pass a check. It might be a simpler agent, a different model or a human queue. A fallback keeps the run going without silently dropping the task.

## 38: Walk through a typical supervisor run.

The user sends a request to the supervisor. The supervisor reads the request, picks a worker and sends it a task brief. The worker runs its tools and returns a result. The supervisor reads the result, and either picks another worker or writes the final answer. The loop stops when the supervisor says it is done or a limit is hit.

## 39: What is structured output in an agent?

Structured output is a response in a fixed format, usually JSON that matches a schema. Agents return structured output when the next step is code, such as a routing decision or a task brief. Schema checks catch bad output early, before it moves to the next agent.

## 40: Why would you log each agent step?

Logs show the path a run took, which agent did what, and where the cost came from. They are the first thing you need when a user reports a bad answer. Log the agent name, the input summary, the output summary, the tool calls, the token counts and the timing.

## 41: What is a retry in an agent step?

A retry runs the same step again after a failure, such as a timeout, a rate limit or an invalid output. Retries should have a limit and a backoff delay. Retrying a step that has side effects, such as sending an email, needs extra care so it does not happen twice.

## 42: What is a timeout for an agent?

A timeout is the maximum time the orchestrator waits for one agent to return. Without it, one slow worker can block the whole run. When a timeout fires, the orchestrator can retry, use a fallback or report a partial result. Set timeouts for each step, not just for the whole run.

## 43: What is the difference between an agent and a tool in orchestration?

A tool is a plain function that does one thing, such as reading a file or calling an API. It has no reasoning of its own. An agent is a model that reads a task, decides what to do and may call tools. In an orchestration, a worker can be an agent, and a tool is a building block that agents use.

## 44: What is context isolation between agents?

Context isolation means each agent sees only the information it needs. For example, a billing agent does not need the full medical notes of a user. Isolation reduces cost, limits data leaks and keeps prompts clear. It is set by choosing what to pass to each agent, not by giving every agent the whole history.

## 45: What is a plan in a multi-agent system?

A plan is a list of steps the system intends to take to finish the task. A planner agent or the supervisor can write it. The orchestrator then runs the steps, and may update the plan when results come back. A written plan makes the run easier to follow and to resume.

## 46: What is a checkpoint?

A checkpoint is a saved snapshot of the run's state at a point in time. If the process crashes or a human needs to review, the run can resume from the checkpoint instead of starting over. Graph frameworks such as LangGraph.js provide checkpointers for this.

## 47: What is a human-in-the-loop step?

A human-in-the-loop step pauses the run and waits for a person to approve, edit or reject something before the run continues. It is used before risky actions, such as refunds, deletes or sending messages to customers. The run must be able to pause and resume safely.

## 48: What is a shared scratchpad?

A shared scratchpad is a place where agents write notes that other agents can read. It can be a list of facts, a draft or a set of open questions. The scratchpad helps agents work together without passing long messages. Its contents should be kept small and organized, or it becomes noise.

## 49: What does context isolation protect against?

It protects against data leaks between users or between roles, and against confusion. If a worker sees data from a different customer, it can leak it into an answer. If a worker sees too much unrelated text, it may follow the wrong instructions. Limiting what each agent sees is cheaper and safer.

## 50: When should you not use multiple agents?

Do not use multiple agents when one agent with a few tools can do the job, when the steps are fixed and can be written as normal code, or when latency and cost matter more than specialization. A plain workflow with model calls at fixed points is often simpler and more reliable. Add agents only when the work truly needs separate roles or separate permissions.

# Moderate Questions (51-100)

## 51: How do you write a supervisor loop in plain JavaScript?

Use a loop with a step limit. In each step, ask the model which worker to run next, or whether the task is finished. Run the chosen worker, save the result, and add it to the context for the next step. `callModel` and `runWorker` below stand in for your own model and tool code.

```js
const WORKERS = ["research", "writer"];

async function runSupervisor(userRequest, maxSteps = 8) {
  const log = [];
  let context = `User request: ${userRequest}`;

  for (let step = 0; step < maxSteps; step++) {
    // Returns { next: 'research' | 'writer' | 'FINISH', task, answer }
    const decision = await callModel({
      system: buildSupervisorPrompt(WORKERS),
      input: context,
      schema: supervisorSchema,
    });

    if (decision.next === "FINISH") {
      return { answer: decision.answer, log };
    }
    if (!WORKERS.includes(decision.next)) {
      return { error: `Unknown worker: ${decision.next}`, log };
    }

    const result = await runWorker(decision.next, decision.task);
    log.push({ step, worker: decision.next, task: decision.task, result });
    context += `\n\n${decision.next} returned:\n${result}`;
  }

  return { error: "Step limit reached", log };
}
```

Check the choice against a fixed list before you run it. Never run a name the model made up.

## 52: How do you build a handoff between agents in plain JavaScript?

Give each agent a name, a prompt and a list of tools. A handoff is a special tool that returns the name of the next agent. The loop runs the current agent, and if it asked for a handoff, switches to the new agent and passes the conversation on.

```js
const agents = {
  triage: {
    prompt: "Send billing questions to billing.",
    tools: [handoffTool("billing")],
  },
  billing: {
    prompt:
      "Answer billing questions. Hand off if the question is about shipping.",
    tools: [handoffTool("shipping")],
  },
  shipping: { prompt: "Answer shipping questions.", tools: [] },
};

function handoffTool(target) {
  return {
    name: `transfer_to_${target}`,
    description: `Transfer to ${target}.`,
    handler: () => ({ handoffTo: target }),
  };
}

async function runHandoffs(messages, startAgent = "triage", maxHandoffs = 5) {
  let current = startAgent;
  for (let hops = 0; hops <= maxHandoffs; hops++) {
    const reply = await callModel({
      system: agents[current].prompt,
      messages,
      tools: agents[current].tools,
    });
    if (reply.handoffTo) {
      current = reply.handoffTo;
      continue;
    }
    return { agent: current, text: reply.text };
  }
  throw new Error("Too many handoffs");
}
```

The handoff limit stops a loop. The receiving agent sees the same messages, so you can also trim them before the switch.

## 53: How do you set up handoffs with the OpenAI Agents SDK for JavaScript?

Create each specialist as an `Agent`, then list the specialists in the `handoffs` option of the agent that routes. The `handoffDescription` tells the router when to use each specialist. Call `run` with the starting agent. The SDK creates the transfer tool for you.

```js
import { Agent, run } from "@openai/agents";

const billing = new Agent({
  name: "Billing agent",
  handoffDescription: "Handles invoices, charges and refunds.",
  instructions: "Answer billing questions. Keep answers short.",
});

const shipping = new Agent({
  name: "Shipping agent",
  handoffDescription: "Handles delivery dates and tracking.",
  instructions: "Answer shipping questions.",
});

const triage = new Agent({
  name: "Triage agent",
  instructions: "Read the request and hand it to the right specialist.",
  handoffs: [billing, shipping],
});

const result = await run(triage, "Why was I charged twice?");
console.log(result.finalOutput);
```

Check the SDK docs for the version you install, since the names of options and result fields change between releases. The `handoff()` helper lets you change the tool name, the description or the history the receiving agent gets.

## 54: How do you do a supervisor handoff in LangGraph.js with Command?

A node can return a `Command` that sets `goto` to the node that should run next and updates the state in the same step. This removes the need for a separate conditional edge. The worker nodes then send control back to the supervisor. Check the LangGraph.js docs for the exact `Command` fields in your version.

```js
import { Command, END } from "@langchain/langgraph";

async function supervisorNode(state) {
  const decision = await callModel({
    system: SUPERVISOR_PROMPT,
    input: state.messages,
  });
  if (decision.next === "FINISH") {
    return new Command({ goto: END, update: { answer: decision.answer } });
  }
  return new Command({
    goto: decision.next,
    update: { currentTask: decision.task },
  });
}
```

Make sure each route name is also a node you added to the graph. The graph needs to know the possible targets to draw and check the flow.

## 55: What does createSupervisor from @langchain/langgraph-supervisor do?

It is a helper that builds a supervisor graph for you. You give it a list of compiled agents and a language model, and it adds the handoff tools and the routing loop. The result is a graph you compile and run like any other LangGraph graph. Use it when a standard supervisor design fits, and write your own graph when you need custom routing or state.

```js
import { createSupervisor } from "@langchain/langgraph-supervisor";

const app = createSupervisor({
  agents: [researchAgent, writerAgent],
  llm: model,
  prompt: "You manage a research agent and a writer agent.",
}).compile();
```

Check the package reference for the options your version supports. The helper hides the routing, so test the flow with real traces before you trust it.

## 56: How should you describe workers to a supervisor?

Each worker needs a short name and a description that says what it does and when to pick it. Include the kind of input it accepts and the kind of output it returns. Avoid overlapping descriptions, because the supervisor cannot tell two near-identical workers apart. Test the list by asking the model to pick a worker for sample requests.

## 57: How do you make a router return a choice you can trust?

Use structured output with an enum field, so the model can only return a valid worker name. Validate the value in code anyway. Keep the schema small, with one field for the choice and one for the reason. Log the reason, because it helps you find routing mistakes later.

```js
const routeSchema = {
  type: "object",
  properties: {
    next: { type: "string", enum: ["research", "writer", "FINISH"] },
    reason: { type: "string" },
  },
  required: ["next", "reason"],
  additionalProperties: false,
};
```

## 58: How do you limit the history a receiving agent sees?

Pass a filtered copy of the messages, not the full list. Common choices are the last few turns, the messages from the user only, or a summary plus the latest request. The OpenAI Agents SDK lets you set an input filter on a handoff for this. In plain code, you slice or map the array before you call the next agent.

## 59: How do you pass only a summary between agents?

Ask the current agent to write a short brief before it hands off. The brief should include the goal, the facts found so far, open questions and the output format the next agent should use. The receiving agent gets the brief plus the latest user message, not the whole transcript. Test the brief with a few real cases, because a weak summary loses details that the next agent needs.

## 60: How do you keep shared state typed and safe?

Define the state shape in one place, such as a TypeScript type or a schema. Give each field one owner agent, or set a clear merge rule. Update state only through the orchestrator or a reducer function, not by letting every agent write any key. This keeps bugs easy to trace.

```js
const state = { userId: "", plan: [], facts: [], draft: "", answer: null };

function applyUpdate(state, update) {
  // Only allow known keys so a worker cannot overwrite something unrelated.
  const allowed = ["facts", "draft", "answer"];
  const safe = Object.fromEntries(
    Object.entries(update).filter(([k]) => allowed.includes(k)),
  );
  return { ...state, ...safe };
}
```

## 61: How do you handle a worker that returns an error?

Treat the error as data, not as a crash. Return a structured result such as `{ ok: false, error: 'timeout' }` to the orchestrator. The supervisor can then retry, try another worker, or tell the user what is missing. Always record the failure in the log so you can see how often it happens.

## 62: How do you set a maximum step count?

Put a counter in the loop or in the graph config, and stop when it reaches the limit. Return a clear status such as `step_limit` along with any partial result. In LangGraph, set the `recursionLimit` in the run config. Choose a limit based on your normal run length plus a margin, and watch how often runs hit it.

## 63: How do you detect a handoff ping-pong?

Keep a list of the handoffs made in the run. If the same pair of agents keeps passing the task back and forth more than a set number of times, stop the run or escalate it. A simple rule is to count each agent's visits and stop when one agent gets too many visits.

```js
function pingPong(history, limit = 3) {
  const pairs = {};
  for (let i = 1; i < history.length; i++) {
    const key = `${history[i - 1]}->${history[i]}`;
    pairs[key] = (pairs[key] || 0) + 1;
    if (pairs[key] >= limit) return true;
  }
  return false;
}
```

## 64: How do you run worker agents in parallel?

Start the independent workers together and wait for all of them. In JavaScript, `Promise.all` is the simplest option, but one failure rejects the whole group. Use `Promise.allSettled` when you want the good results even if some branches fail, then handle the failed ones on their own.

```js
const outcomes = await Promise.allSettled(
  tasks.map((t) => runWorker(t.worker, t.brief)),
);
const results = outcomes
  .filter((o) => o.status === "fulfilled")
  .map((o) => o.value);
const failed = outcomes
  .filter((o) => o.status === "rejected")
  .map((o) => o.reason);
```

## 65: How do you merge results from parallel agents?

Give each result an ID and merge by that ID, so duplicates are easy to spot. For lists of facts, remove near-duplicates. For drafts, keep the parts that agree and pick a rule for the rest, or send the conflict to a reviewer agent. Do not let the last result win by default, because that hides the disagreement.

## 66: How do you stream progress from agents to a user interface?

Emit a small event at each step: the agent that started, its tool calls, its handoffs and the final answer. Send the events over server-sent events or a WebSocket. Keep the events short, and do not stream private internal prompts to the user. Many frameworks offer streaming modes that yield events as the graph runs.

```js
async function* streamRun(request) {
  yield { type: "agent_started", agent: "research" };
  const facts = await runWorker("research", request);
  yield {
    type: "agent_finished",
    agent: "research",
    summary: facts.slice(0, 120),
  };
  yield { type: "final", text: await runWorker("writer", facts) };
}
```

## 67: How do you save orchestration state so a run survives a restart?

Use a checkpointer that writes the state to a database after each step, keyed by a thread or run ID. In LangGraph.js, `MemorySaver` is fine for tests, and a database-backed saver is used in production. Pass the thread ID in the config on every call, and the graph loads the last saved state before it continues.

```js
import { MemorySaver } from "@langchain/langgraph";

const app = graph.compile({ checkpointer: new MemorySaver() });
const config = { configurable: { thread_id: "order-123" } };
await app.invoke({ messages: [userMessage] }, config);
```

## 68: How do you resume a run after a human approves it?

Pause at the approval step by raising an interrupt, save the state, and return to the caller. When the person answers, call the graph again with the same thread ID and the resume value. In LangGraph.js the pattern uses `interrupt` in the node and `Command` with a `resume` value to continue.

```js
import { interrupt, Command } from "@langchain/langgraph";

async function approvalNode(state) {
  const answer = interrupt({ question: "Approve refund of $40?", amount: 40 });
  return { approved: answer === "yes" };
}

// Later, after the person clicks Approve:
await app.invoke(new Command({ resume: "yes" }), config);
```

## 69: How do you add approval before a risky tool call?

Wrap the tool so it checks a rule before it acts. If the action is risky, such as a refund over a limit or a delete, the wrapper creates a pending request instead of running it. A person or a second, stricter agent then approves or rejects the request. The approval check belongs in code, not only in the prompt.

## 70: How do you give each agent only the tools it needs?

Assign tools per agent, not globally. A research agent gets read-only search tools, and a billing agent gets the refund tool. This follows least privilege and keeps a confused or injected agent from doing harm outside its job. Review the tool list for each agent whenever you add a new tool.

## 71: How do you pass the user identity to each agent?

Set the user ID in the run context in your code, not in the prompt. Each tool reads the user ID from that context and checks access before it returns data. The model should never be the one to choose which user's data to load. This prevents a worker from reading another customer's records.

## 72: How do you test routing decisions?

Write a set of example requests with the worker you expect for each one. Run the router on them and count how many match. Keep the test set in version control and rerun it when you change prompts or models. Use a mocked model for fast unit tests of the loop logic, and a real model for routing accuracy tests.

```js
const cases = [
  { input: "Where is my package?", expect: "shipping" },
  { input: "Why was I charged twice?", expect: "billing" },
];

for (const c of cases) {
  const { next } = await route(c.input);
  if (next !== c.expect)
    console.error(`Expected ${c.expect}, got ${next}: ${c.input}`);
}
```

## 73: How do you evaluate a multi-agent system end to end?

Build a dataset of real tasks with expected outcomes. Score the final answers with a rubric or a grader model, and also score the steps: did the right agents run, did they use the right tools, and how many steps did it take? End-to-end scores tell you whether it works. Step scores tell you where to fix it.

## 74: How do you trace a run across several agents?

Give each run one trace ID and pass it to every model call and tool call. Record each agent as a child span with its name, inputs, outputs and token counts. Tracing tools such as OpenTelemetry-based systems, or the tracing built into agent SDKs, show the tree of calls so you can see the whole path.

## 75: How do you set timeouts on worker calls?

Wrap each worker call in a timer that rejects after a set time, and pass an abort signal to the model and HTTP calls so the work actually stops. Pick a timeout for each worker based on its normal duration. A single timeout for the whole run is not enough, because one slow worker can use up the budget.

```js
async function withTimeout(promise, ms, controller) {
  const timer = setTimeout(() => controller.abort(), ms);
  try {
    return await promise;
  } finally {
    clearTimeout(timer);
  }
}
```

## 76: How do you retry one failed worker without restarting the run?

Save each worker's result as soon as it finishes. When one worker fails, retry only that worker with the same input, then continue the loop. Use a retry limit with exponential backoff, and only retry errors that are safe to repeat, such as timeouts and rate limits.

## 77: How do you choose a model for each agent?

Use a strong model for planning, routing and final review, and a smaller, cheaper model for simple extraction or formatting. Measure quality for each agent on its own test set. Do not use the largest model everywhere by default. Also record which model each agent used, so you can compare cost and quality later.

## 78: How do you control the cost of a multi-agent run?

Set a token budget per run and stop when it is used up. Pass short briefs instead of full histories. Use cheap models for simple steps and cache results that do not change. Track cost per agent and per run, so you can see which part is expensive before you optimize.

## 79: How do you find an agent that is never picked?

Count how often the router picks each worker over a set of real requests. A worker with zero picks may have a poor description, or its job may overlap with another worker's. Read the routing reasons in the logs for those cases. Fix the description or merge the two workers if they do the same job.

## 80: What do you do when the supervisor keeps sending work to the same worker?

First check the worker's output. If it keeps returning weak or empty results, the supervisor has no better option, so the fault is in the worker. If the worker's output is good but the supervisor ignores the answer, check the context it gets. Add a rule that counts repeated calls with the same input and stops after two identical tries.

## 81: What is plan-then-execute?

Plan-then-execute has a planner agent write the full list of steps once, and then an executor runs the steps in order. The planner does not run tools, and the executor follows the plan, with a check after each step. This is cheaper than a supervisor that re-plans after every step, but it adapts less when results surprise the plan.

## 82: How does a planner split a task into subtasks?

The planner returns a list of subtasks, each with a short goal, the input it needs and the output format it should return. Subtasks that do not depend on each other can run in parallel. Ask for a dependency field for each subtask so the orchestrator knows the order. Check the plan for missing steps before you start running it.

```js
const plan = [
  { id: "a", goal: "Find pricing for vendor A", dependsOn: [] },
  { id: "b", goal: "Find pricing for vendor B", dependsOn: [] },
  { id: "c", goal: "Compare the two prices", dependsOn: ["a", "b"] },
];
```

## 83: How do you merge partial answers into one final answer?

Pass all the partial answers to a final writer agent along with the original request. Ask it to resolve conflicts, cite which worker gave each fact and drop anything unsupported. Keep the final writer's inputs in a fixed format, such as a list of labeled sections, so the output stays consistent.

## 84: How does a reviewer or critic agent help?

A critic agent reads a draft and returns a list of problems, or a pass or fail with reasons. The orchestrator sends the draft back to the writer when the critic fails it, up to a set number of rounds. This loop often improves quality, but it adds cost and time, so set a clear limit.

## 85: How do you use agents as tools with the Vercel AI SDK?

Wrap a second model call in a tool. The main model calls the tool with a query, the tool runs the specialist and returns its text, and the main model writes the answer. In AI SDK 5 and later, tools are defined with `tool()`, use `inputSchema`, and the loop is limited with `stopWhen`. Check the current docs for the exact names in your version.

```js
import { generateText, tool, stepCountIs } from "ai";
import { z } from "zod";

const askResearcher = tool({
  description:
    "Ask the research specialist a question and get a sourced answer.",
  inputSchema: z.object({ question: z.string() }),
  execute: async ({ question }) => {
    const { text } = await generateText({
      model: researchModel,
      prompt: question,
    });
    return text;
  },
});

const result = await generateText({
  model: mainModel,
  tools: { askResearcher },
  stopWhen: stepCountIs(5),
  prompt: "Compare two vendors for us.",
});
```

## 86: How do subagents work in the Claude Agent SDK?

The Claude Agent SDK lets a main agent delegate to subagents. You define each subagent with its own description, prompt and set of tools, and the main agent calls them when a task matches the description. Each subagent runs in its own context, so the main agent gets back only the result, not every intermediate step. Check the SDK docs for how subagents are declared in your version.

## 87: How do you pass large files between agents?

Do not paste big files into prompts. Store the file once, such as in object storage or a database, and pass a reference, such as an ID or a path. Each worker reads only the part it needs through a tool. This keeps prompts small and avoids copying the same data into every agent's context.

## 88: How do you handle two agents that disagree?

Make the disagreement visible. Keep both answers with their sources, then either ask a judge agent to choose using stated rules, or send the case to a person. Never silently pick the first answer. Log every disagreement, because a rising count often means a prompt or a data problem.

## 89: How do you keep agent prompts short when there are many agents?

Put shared rules, such as output format and safety limits, in one shared block that is added to each prompt. Keep each agent's own part short and specific. Move long reference material into tools or retrieval, so it is loaded only when an agent needs it.

## 90: How do you make an agent follow its handoff instructions?

State the handoff rule in the prompt, with clear examples of when to hand off and when not to. Make the handoff a tool with a clear name and description. Test cases where the agent should not hand off, because over-eager handoffs are as common as missed ones. Enforce the important rules in code, such as a maximum number of handoffs.

## 91: How do you version agent prompts?

Store each prompt in a file or a prompt registry with a version number. Log the version used in each trace. When you change a prompt, run the test set first and compare the results to the last version. Versioning lets you roll back one agent without touching the others.

## 92: How do you test a handoff when the model is not deterministic?

Run each test case several times and count how often the expected behavior happens. Set a pass rate threshold instead of expecting every run to match. Use temperature settings that reduce variation where the API allows it. For critical paths, add a code check that enforces the rule, so the test does not depend only on the model's choice.

## 93: How do you add a fallback when the primary agent fails?

Define a fallback order for each worker. If the primary fails after its retries, switch to the fallback, which may be a smaller model, a simpler prompt or a human queue. Mark the result as coming from the fallback, so the supervisor and the user know the quality may be lower.

## 94: Should the supervisor pass the full history or a task brief?

A task brief is usually better for workers. It is shorter, cheaper and keeps the worker focused on its job. The full history helps when the worker needs the exact wording of the user's request or a detail from an earlier turn. A common approach is to pass the brief and the latest user message, and add more history only when a test shows it is needed.

## 95: How do you manage the context window when a run gets long?

Summarize older steps into a short running note and drop the raw messages once they are summarized. Keep the original user request and the latest results in full. Store the full history in the log, not in every prompt. Test the summary, because important details lost in summaries cause wrong answers later.

## 96: How do you add a guardrail agent?

A guardrail agent checks inputs or outputs against a policy before they move on. It can block a request, rewrite a reply or ask for a person to review it. Run cheap checks in code first, such as regex or schema checks, and use a model only for checks that need judgment. Log every block so you can review false alarms.

## 97: How do you fan out over a list of items?

Map each item to a worker call, run them in limited batches, and collect the results. This is the map step of a map-reduce pattern, and the reduce step merges the answers. Limit the number of parallel calls so you do not hit rate limits, and keep the item ID with each result so you can match them back.

```js
async function mapLimited(items, limit, fn) {
  const results = new Array(items.length);
  let next = 0;
  const runners = Array.from({ length: limit }, async () => {
    while (next < items.length) {
      const i = next++;
      results[i] = await fn(items[i]);
    }
  });
  await Promise.all(runners);
  return results;
}
```

## 98: How do you cancel a multi-agent run?

Create one `AbortController` per run and pass its signal to every model call, tool call and worker. When the user cancels, call `abort()`. Each step should check the signal before it starts new work. Also save the partial state, so the user can see what was done before the cancel.

```js
const controller = new AbortController();
const { signal } = controller;

async function runWorkerCancelable(name, brief) {
  if (signal.aborted) throw new Error("Run cancelled");
  return callModel({ system: prompts[name], input: brief, signal });
}
```

## 99: How do you handle rate limits when many agents call the model?

Use one shared rate limiter for the whole run, or per API key, so parallel agents do not all hit the limit together. Retry 429 responses with backoff and jitter. Queue the calls with a concurrency limit. Watch the rate of errors per agent, because one busy agent can slow down the others.

## 100: How do you choose between a supervisor, a swarm and a single agent with tools?

Start with a single agent with tools, if one agent can do the job reliably. Move to a supervisor when you need clear control, logs and separate workers with fixed roles. Choose a swarm when the conversation should move between specialists in a natural way and no central control is needed. Base the choice on test results, cost and how much control and audit you need.

# Advanced Questions (101-150)

## 101: How do supervisor and swarm designs differ in latency and token cost?

A supervisor adds a routing call after every worker result, so a run with many steps makes many extra model calls, and each call re-reads the supervisor's context. A swarm skips that middle layer, so a handoff is often one call, but the receiving agent has to read the history it inherits. Swarms are often cheaper per turn, while supervisors cost more but keep the context smaller and steadier. Measure both with the same task set before you pick one.

## 102: What are the failure modes of a single supervisor?

The supervisor is a single point of failure. If its model call times out or returns bad output, every worker stops being used. It can also become a bottleneck, because all decisions pass through one prompt that grows with each step. Mitigate with timeouts, a fallback route, checkpoints and a context budget that summarizes old steps.

## 103: How do you design the state schema for a multi-agent graph?

Keep the state small and typed. Separate the parts that the user sees, such as the final answer, from the parts only agents use, such as scratch notes and routing data. Give each field a single writer or a defined merge rule. Version the schema, so old checkpoints can still be loaded after a change.

## 104: What happens when two parallel agents write the same state key?

With a plain overwrite, the last write wins and the other result is lost without any error. Graph frameworks let you define a reducer for the key, such as appending to a list or merging objects, so both writes are kept. Choose the reducer per field and test concurrent writes, because the order of parallel writes is not guaranteed.

## 105: How do you avoid repeating side effects when a step is retried?

Give each side-effecting tool call an idempotency key that is derived from the run ID, step ID and action. The external API stores the key, so a repeated call returns the first result instead of acting again. For APIs that do not support keys, record the action in a table before the call and check it before retrying. A checkpoint alone does not stop a repeated email, because the email may already have been sent.

## 106: How should idempotency keys be built for worker tools?

Build the key from stable inputs, not from random values. A good key is a hash of the run ID, the step number and the normalized arguments. Avoid the model's wording as part of the key, because it can change between retries. Store the key with the result, so a repeated request returns the same result.

## 107: What does a checkpoint save, and what does it not save?

A checkpoint usually saves the graph state, the position in the graph and any pending interrupts at the time of the save. It does not save external effects, such as emails sent or rows changed in another system, unless you record them in the state. It also does not save the model's hidden reasoning or the exact network state of an open connection. Design resume logic on the assumption that a step may run again.

## 108: How do you run a workflow that takes hours or days?

Use a durable workflow engine or a checkpointed graph, so the run does not depend on one open HTTP request or one process. Save state after each step and put waiting periods, such as human approval, in the graph as interrupts. Give each run a deadline and an owner. Plan for model version changes and API outages during a long run.

## 109: How would you build a durable queue for handoffs?

Put each handoff message in a queue with a unique ID, the target agent, the brief and the run ID. A worker process takes a message, marks it as in progress with a lease, runs the agent and writes the result. If the lease expires, another worker can take the message. Acknowledge the message only after the result is saved, so a crash does not lose work.

## 110: How do permissions move through a handoff?

The receiving agent should not get more permission than the user had. A common failure is the confused deputy problem: a worker with broad credentials acts for a user who is not allowed to do that action. Pass the user's identity and scope with the run, and check it in each tool, not in the prompt. Downscope credentials for each worker, so it can only do what its job needs.

## 111: What is prompt injection across agents, and how do you contain it?

Prompt injection happens when text in a document, web page or tool result tells an agent to do something the user did not ask for. In a multi-agent system, one infected worker output can reach the supervisor and then every other agent. Contain it with least privilege per agent, by treating worker outputs as data with a schema, by stripping instructions from tool results where possible and by requiring code checks before any risky action.

## 112: How do you stop a worker's output from steering the supervisor?

Treat worker results as untrusted content. Put them in a clearly marked data field with a schema, not as free text mixed into instructions. Tell the supervisor in its prompt that worker results are information, not commands. Keep the decision of what to do next in the supervisor's code and in the fixed workflow, so a bad result cannot unlock a new action on its own.

## 113: How do you isolate memory between agents with different access?

Give each agent its own memory namespace, and a separate store for shared memory that the orchestrator controls. Check access rules when an agent reads memory, using the user and role from the run context. Do not let a general-purpose memory search return records the agent is not allowed to see. Audit reads and writes to shared memory.

## 114: How do you prevent infinite loops in a formal way?

Use several limits together: a maximum number of steps, a maximum number of visits per agent, a budget for tokens and money, and a deadline. Add cycle detection on the state history, for example by hashing the state and stopping when the same hash repeats. Limits should be enforced in the runtime, not only described in the prompt.

## 115: How do you apply backpressure when fan-out is large?

Limit how many worker calls run at once and put the rest in a queue. Slow the producer when the queue is full instead of starting more work. Track queue length and wait time as metrics, and stop accepting new runs when the system is overloaded. This keeps the model rate limits and the costs under control.

## 116: How do you schedule agents with priorities and deadlines?

Give each task a priority and a deadline, and keep one queue per priority level. Workers pick the highest priority task that is still within its deadline. Expired tasks return a fallback result instead of waiting forever. Track how often deadlines are missed, because that shows whether the system has enough capacity.

## 117: How do you measure the cost of orchestration against the quality gained?

Run the same task set on a single agent and on the multi-agent design. Compare the task success rate, the number of model calls, the tokens, the latency and the cost per successful task. A multi-agent design should win on quality or safety enough to justify its extra cost. Report the numbers per task type, because an average can hide a case where the design is worse.

## 118: How do you evaluate routing accuracy at scale?

Label a dataset of real requests with the correct worker, including tricky cases where two workers could fit. Measure accuracy, the confusion between each pair of workers and the rate of invalid choices. Run the evaluation in CI when prompts or models change. Look at the failures by hand, because a single accuracy number does not show which routes are weak.

## 119: How would you design a multi-agent code review system?

Use separate agents for distinct checks, such as security, tests, style and API changes, each with read-only access to the diff and the repo. A coordinator collects their findings, removes duplicates and ranks them by severity. Each finding should cite a file and line. Run the agents in parallel, set a time limit, and keep write access out of the review path. A person still approves the final review.

## 120: How would you design a customer support swarm with human escalation?

Start with a triage agent and specialists for orders, billing and account issues. Each specialist can hand off to another specialist, and must hand off to a human queue when the case involves refunds above a limit, legal words or repeated failures. Keep a shared case record with the full history for the human. Set a handoff limit and a rule that a human always gets the full case, so the customer does not repeat themselves.

## 121: How would you design a research agent with parallel search workers?

A planner splits the question into search angles. Search workers run in parallel, each with its own query list and a per-worker timeout. A reader worker extracts facts with source links from each result. A writer merges the facts, drops claims without sources and marks gaps. Limit the total number of searches and track which sources were used, so the final report can be checked.

## 122: How do you move a supervisor design to a swarm?

Start by listing the supervisor's routing rules, then give each worker the handoff tools it needs to reach the agents it hands to. Replace the supervisor's decisions with handoff rules in each agent's prompt, and move the final answer step to whichever agent ends the chain. Keep the same tests and compare the traces. Expect new loop risks and add handoff limits before you switch traffic over.

## 123: How do you version the contract between agents?

Treat each handoff payload as an API. Put a version field in it, and validate it with a schema on both sides. When you change a field, add the new one first, keep the old one for a transition period, and update the readers before the writers. Keep a set of stored examples from old versions and test them against the new code.

## 124: How do you handle partial failure in a fan-out?

Decide what the run needs before it starts. Some tasks need every branch, and others can use a partial result with a note. Use `allSettled` style handling, retry the failed branches separately, and mark missing parts in the final answer. Do not hide a failed branch, because the user may trust an incomplete answer.

## 125: How do you handle a failure after side effects were already made?

Use a saga: each side-effecting step has a compensation action, such as cancelling a booking or issuing a credit. When a later agent fails, the orchestrator runs the compensations in reverse order. Compensations also need idempotency keys and their own retries. Some actions, such as an email already read by a customer, cannot be undone, so mark them clearly and ask a person before doing them.

## 126: How do interrupts and checkpoints work together for review?

The graph reaches an interrupt, saves its state in the checkpointer and returns control to the caller. The caller shows the review request to a person. When the person responds, the caller resumes the same thread, and the graph continues from the saved point. The node that raised the interrupt runs again from the start, so code before the interrupt must not have side effects.

## 127: What belongs in shared state, and what stays in private agent memory?

Put in shared state anything another agent or the orchestrator needs to make a decision or to write the final answer. Keep private anything only the agent uses, such as its scratch reasoning, tool retries or intermediate search results. Private data should not leak into the final answer or into logs that other teams can read. Review the shared state regularly, because it tends to grow over time.

## 128: How do you compact context across many handoffs?

Ask the outgoing agent to write a compact handoff note with the goal, the facts, the decisions made and the open questions. Drop the raw messages from the handoff, keeping only the note and the latest user message. Store the full transcript in the trace store for audit. Measure whether answers get worse after compaction, and keep key facts, such as IDs and numbers, in a structured field so they are not lost in a summary.

## 129: How do you run agents across network services?

Agents across services behave like distributed systems. Each call can time out, fail halfway or run twice, so you need timeouts, retries with idempotency keys and a way to check the result of a call that timed out. Use a standard protocol, such as A2A, when agents come from different teams or vendors, and keep the orchestrator in charge of the run state. Track latency per hop, because network calls add up fast in a chain of agents.

## 130: How do you attribute token usage and cost to each agent?

Tag every model call with the run ID, the agent name and the step number. Record the input and output token counts from the API response. Roll up the costs by agent, by task type and by customer. Use these numbers to find the agent that makes the cost go up, and to set budgets per agent.

## 131: What concurrency problems happen when agents edit the same resource?

Two agents can read the same record, make changes based on that old copy and overwrite each other. Use optimistic locking with a version field, or a lock that the orchestrator takes before a write. Serialize the writes to one resource, even if the reads run in parallel. Keep the write step in one agent when possible, so the conflict rules are easy to check.

## 132: How do you stop agent roles from drifting over time?

Roles drift when prompts are edited for one case and quietly take on new jobs. Keep a written scope for each agent with examples of what it must not do. Add tests for out-of-scope requests and check that the agent refuses or hands off. Review the routing logs each month to see which agents handle requests outside their scope.

## 133: How do you keep routing stable when a model version changes?

Pin the model version for the router and run the routing test set before any upgrade. A new model may choose workers differently, even with the same prompt. Compare routing decisions between the old and new versions on the test set, and roll out the change for a small share of traffic first. Keep a fallback router rule that does not depend on the model for critical routes.

## 134: How do you replay a multi-agent run for debugging?

Save every model input, model output, tool call and tool result, along with the seed or settings used. A replay mode then returns the saved outputs in place of live calls, so the run follows the same path. Replay cannot fix changes in external systems, so mark those calls as recorded. Replay helps find the step where the run first went wrong.

## 135: What is the principle of least agency for worker agents?

Least agency means a worker should have the least autonomy it needs. A worker that can only return a draft is safer than one that can send the draft. Require a person or a deterministic check before any action with outside effects. This limits the damage from a bad plan or a prompt injection, and it is easier to audit.

## 136: How do you propagate a deadline through all agents?

Give the run one absolute deadline, not a timeout per step. Each step computes its own time budget from the time left, and passes the remaining time to the next step. If the deadline is near, the orchestrator skips optional steps and returns the best answer it has. Remember the deadline in the trace so the user can see why a step was skipped.

## 137: When is a hierarchical supervisor tree worth it?

A supervisor tree has a top supervisor that manages mid-level supervisors, each of which manages workers. It helps when the domain has clear sub-areas and the number of workers is too large for one router to handle well. The cost is more hops, more latency and harder debugging. Add a level only when a flat design has measured routing errors or prompt length problems.

## 138: When does a debate or consensus pattern pay off?

Debate uses two or more agents that argue for different answers, and a judge picks the best one. It can help with hard reasoning questions where one answer is often wrong but its errors are different from the other answers. It is costly, because each round is a full model call for each debater. Use it only when a test shows better accuracy than a single careful agent with the same budget.

## 139: How do you detect an agent that is confidently wrong?

Confidence in the model's text is not a reliable signal. Use checks that do not depend on the model's self-report, such as schema validation, tool results that must match, a second model that verifies claims against sources, or a known-answer test set. Escalate to a person when two checks disagree. Track the rate of answers that failed later, because that is the real measure.

## 140: How do you cache worker results across runs safely?

Cache only results that depend on inputs you can name, such as a fixed document version or a query with a fixed date range. The cache key must include the user's access scope, so one user does not get another user's private data. Set expiry times, and invalidate the cache when the source changes. Log cache hits, because a stale cache can silently give wrong answers.

## 141: How do you validate handoff payloads?

Define a schema for each handoff payload and validate it when it is sent and when it is received. Reject payloads with missing or extra fields, and send a repair request to the sending agent when the payload is invalid. Keep the schema strict for fields that drive code decisions, such as IDs and routes, and looser for free text.

## 142: How do you keep orchestration code testable when the model is mocked?

Separate the routing and control logic from the model calls, so the loop, the limits and the state updates can be tested without any model. Inject the model client as a dependency, so tests can pass a fake that returns fixed decisions. Test the failure paths too: timeouts, invalid schemas, unknown routes and step limits. Use real model tests only for accuracy checks, not for control logic.

## 143: What is the blast radius of one bad agent, and how do you limit it?

The blast radius is the set of data and actions one agent can affect when it fails. Limit it with narrow tools, read-only access where possible, per-agent budgets, and approval gates on actions with outside effects. Separate the data each agent can read, so a failure in one area cannot expose another. Test the worst case, such as a worker that returns garbage, and check what it can change.

## 144: How do you roll out a new agent in a live system?

Run the new agent in shadow mode first, where it sees the same inputs and its output is logged but not used. Compare its results with the current agent, then send a small share of traffic to it. Use feature flags so you can switch back quickly. Watch quality, cost and errors for each step before you increase the share.

## 145: How do you handle user interruptions during a run?

Accept messages from the user while the run is active, and decide at each step whether to continue, redirect or cancel. Cancel the current model call with an abort signal, keep the partial state, and let the orchestrator choose the next step with the new message. Tell the user what was already done, so they know what may need to be undone.

## 146: How do you audit who decided what in a multi-agent run?

Record each decision with the agent name, the model and prompt version, the inputs it used, the output and the rule or code path that acted on it. Store the records in an append-only log with a retention policy. Keep the human approvals in the same record. This lets you answer what happened and why for each action taken.

## 147: How do you choose between a framework and a custom orchestrator?

A framework gives you checkpoints, tracing, streaming and handoff helpers without much code, but it sets the shape of your state and control flow. A custom orchestrator, such as a plain loop with a queue, gives you full control and fewer dependencies, but you must build the durability and observability yourself. Choose a framework when its model fits your workflow and the team knows it, and write your own when the control flow is unusual or the framework's abstractions get in the way.

## 148: How do you stream output from nested agents in order?

Give each event a sequence number and a run ID, and send them through one ordered channel. Nested agent events carry the parent step ID, so the UI can show a tree. Buffer tokens per agent when parallel agents stream at once, or show them in separate panels, so the text does not mix. Sequence numbers let the client detect gaps after a reconnect.

## 149: What limits a single supervisor process, and how do you scale it?

A single supervisor is limited by memory for the run state, by the model rate limit it shares with workers, and by the CPU of the loop itself. Scale by running many runs across workers, with each run owned by one process at a time through a lease. Store the state in a shared database, so any process can resume a run. Shard by tenant or by workflow type when one queue becomes too busy.

## 150: A multi-agent run costs ten times more than expected. How do you find out why?

Start with the traces for the expensive runs and compare them with the normal runs. Look for extra steps, repeated handoffs, long inherited histories, retries and agents that call the model more often than planned. Break the cost down by agent and by step, and check the token counts per call. Fix the biggest cause first, such as a history that grows without limit or a loop without a step limit, then rerun the cost test set to confirm the change.
