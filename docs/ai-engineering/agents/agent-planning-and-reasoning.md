# Agent Planning and Reasoning Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on how AI agents plan and reason. It covers chain of thought, ReAct, Tree of Thoughts, plan-and-execute, ReWOO, LLMCompiler, Reflexion and self-critique, plus reasoning models and thinking budgets. There are 50 easy, 50 moderate and 50 advanced questions. The answers describe patterns and the papers behind them, with frameworks such as LangGraph.js mentioned where they fit. They are not tied to one model or framework version, and code examples use plain JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a reasoning step in an LLM agent?](#1-what-is-a-reasoning-step-in-an-llm-agent)
- [2: What is chain of thought prompting?](#2-what-is-chain-of-thought-prompting)
- [3: What is zero-shot chain of thought?](#3-what-is-zero-shot-chain-of-thought)
- [4: What is few-shot chain of thought?](#4-what-is-few-shot-chain-of-thought)
- [5: Why does writing out steps help the model get better answers?](#5-why-does-writing-out-steps-help-the-model-get-better-answers)
- [6: What is self-consistency?](#6-what-is-self-consistency)
- [7: What is the ReAct pattern?](#7-what-is-the-react-pattern)
- [8: What do Thought, Action and Observation mean in ReAct?](#8-what-do-thought-action-and-observation-mean-in-react)
- [9: How is the action in ReAct carried out?](#9-how-is-the-action-in-react-carried-out)
- [10: What is an observation in ReAct?](#10-what-is-an-observation-in-react)
- [11: How does ReAct differ from chain of thought alone?](#11-how-does-react-differ-from-chain-of-thought-alone)
- [12: What is a plan in an agent?](#12-what-is-a-plan-in-an-agent)
- [13: What is plan-and-execute?](#13-what-is-plan-and-execute)
- [14: What is the difference between a planner and an executor?](#14-what-is-the-difference-between-a-planner-and-an-executor)
- [15: What is replanning?](#15-what-is-replanning)
- [16: What is Reflexion?](#16-what-is-reflexion)
- [17: What are the actor, evaluator and self-reflection parts of Reflexion?](#17-what-are-the-actor-evaluator-and-self-reflection-parts-of-reflexion)
- [18: What is self-critique?](#18-what-is-self-critique)
- [19: What is Self-Refine?](#19-what-is-self-refine)
- [20: What is a thinking budget?](#20-what-is-a-thinking-budget)
- [21: What is a reasoning model?](#21-what-is-a-reasoning-model)
- [22: How does a reasoning model differ from a normal chat model in an agent?](#22-how-does-a-reasoning-model-differ-from-a-normal-chat-model-in-an-agent)
- [23: Why do reasoning models use more tokens and more time?](#23-why-do-reasoning-models-use-more-tokens-and-more-time)
- [24: What is a scratchpad in agent reasoning?](#24-what-is-a-scratchpad-in-agent-reasoning)
- [25: What is a stop condition in a reasoning loop?](#25-what-is-a-stop-condition-in-a-reasoning-loop)
- [26: Why do you need a step limit when an agent reasons?](#26-why-do-you-need-a-step-limit-when-an-agent-reasons)
- [27: What does grounded reasoning mean?](#27-what-does-grounded-reasoning-mean)
- [28: What is an unfaithful chain of thought?](#28-what-is-an-unfaithful-chain-of-thought)
- [29: Should reasoning text be shown to end users?](#29-should-reasoning-text-be-shown-to-end-users)
- [30: What is least-to-most prompting?](#30-what-is-least-to-most-prompting)
- [31: What is plan-and-solve prompting?](#31-what-is-plan-and-solve-prompting)
- [32: How is a tool call inside a ReAct loop different from a text action?](#32-how-is-a-tool-call-inside-a-react-loop-different-from-a-text-action)
- [33: What is a dead end in agent search?](#33-what-is-a-dead-end-in-agent-search)
- [34: What is backtracking?](#34-what-is-backtracking)
- [35: What is Tree of Thoughts?](#35-what-is-tree-of-thoughts)
- [36: What is a thought in Tree of Thoughts?](#36-what-is-a-thought-in-tree-of-thoughts)
- [37: What is the difference between a single path and a tree search?](#37-what-is-the-difference-between-a-single-path-and-a-tree-search)
- [38: What is a verifier in an agent?](#38-what-is-a-verifier-in-an-agent)
- [39: What is majority voting?](#39-what-is-majority-voting)
- [40: What is a todo list tool for an agent?](#40-what-is-a-todo-list-tool-for-an-agent)
- [41: How does an agent know it is done?](#41-how-does-an-agent-know-it-is-done)
- [42: What is the difference between implicit and explicit planning?](#42-what-is-the-difference-between-implicit-and-explicit-planning)
- [43: Is a plan a guess or a commitment?](#43-is-a-plan-a-guess-or-a-commitment)
- [44: What is a final answer action?](#44-what-is-a-final-answer-action)
- [45: What are thinking tokens and output tokens?](#45-what-are-thinking-tokens-and-output-tokens)
- [46: What is interleaved thinking?](#46-what-is-interleaved-thinking)
- [47: Why should the planner and the executor use different prompts?](#47-why-should-the-planner-and-the-executor-use-different-prompts)
- [48: What is a step result?](#48-what-is-a-step-result)
- [49: What is a self-check?](#49-what-is-a-self-check)
- [50: What is the role of an agent's reasoning in tool choice?](#50-what-is-the-role-of-an-agents-reasoning-in-tool-choice)

### Moderate Questions (51-100)

- [51: How do you build a basic ReAct loop in plain JavaScript?](#51-how-do-you-build-a-basic-react-loop-in-plain-javascript)
- [52: How do you parse actions from a text-format ReAct output?](#52-how-do-you-parse-actions-from-a-text-format-react-output)
- [53: How do you stop a ReAct agent from running forever?](#53-how-do-you-stop-a-react-agent-from-running-forever)
- [54: How do you feed observations back to the model?](#54-how-do-you-feed-observations-back-to-the-model)
- [55: How should a tool error be handled inside a ReAct loop?](#55-how-should-a-tool-error-be-handled-inside-a-react-loop)
- [56: How do you build a plan-and-execute loop in Node.js?](#56-how-do-you-build-a-plan-and-execute-loop-in-nodejs)
- [57: How do you decide when to replan?](#57-how-do-you-decide-when-to-replan)
- [58: How should the plan be stored?](#58-how-should-the-plan-be-stored)
- [59: How do you run plan steps in parallel?](#59-how-do-you-run-plan-steps-in-parallel)
- [60: What is ReWOO?](#60-what-is-rewoo)
- [61: What are the placeholders in a ReWOO plan?](#61-what-are-the-placeholders-in-a-rewoo-plan)
- [62: What is the cost advantage of ReWOO?](#62-what-is-the-cost-advantage-of-rewoo)
- [63: What is LLMCompiler?](#63-what-is-llmcompiler)
- [64: How does a dependency graph of tasks run?](#64-how-does-a-dependency-graph-of-tasks-run)
- [65: How do you write a Reflexion loop in JavaScript?](#65-how-do-you-write-a-reflexion-loop-in-javascript)
- [66: What should a Reflexion memory contain?](#66-what-should-a-reflexion-memory-contain)
- [67: How do you keep reflection memory from growing too large?](#67-how-do-you-keep-reflection-memory-from-growing-too-large)
- [68: What is the difference between a rubric critique and a free-form critique?](#68-what-is-the-difference-between-a-rubric-critique-and-a-free-form-critique)
- [69: Why should the critic be a separate model call or model?](#69-why-should-the-critic-be-a-separate-model-call-or-model)
- [70: When can self-critique make an answer worse?](#70-when-can-self-critique-make-an-answer-worse)
- [71: How do you set a thinking budget for a reasoning model?](#71-how-do-you-set-a-thinking-budget-for-a-reasoning-model)
- [72: How does max_tokens relate to a thinking budget?](#72-how-does-max_tokens-relate-to-a-thinking-budget)
- [73: How do you choose between a cheap model and a reasoning model for planning?](#73-how-do-you-choose-between-a-cheap-model-and-a-reasoning-model-for-planning)
- [74: How do you use extended thinking with tool use?](#74-how-do-you-use-extended-thinking-with-tool-use)
- [75: How do you stream reasoning progress to the user?](#75-how-do-you-stream-reasoning-progress-to-the-user)
- [76: How do you test a planner?](#76-how-do-you-test-a-planner)
- [77: How do you evaluate the reasoning quality of an agent?](#77-how-do-you-evaluate-the-reasoning-quality-of-an-agent)
- [78: How do you build a plan-and-execute graph with LangGraph.js?](#78-how-do-you-build-a-plan-and-execute-graph-with-langgraphjs)
- [79: How do you add a replan edge in a graph?](#79-how-do-you-add-a-replan-edge-in-a-graph)
- [80: Why checkpoint agent state between steps?](#80-why-checkpoint-agent-state-between-steps)
- [81: How do you add a human approval step to a plan?](#81-how-do-you-add-a-human-approval-step-to-a-plan)
- [82: What should the system prompt of a planner contain?](#82-what-should-the-system-prompt-of-a-planner-contain)
- [83: How do you get a structured plan from the model?](#83-how-do-you-get-a-structured-plan-from-the-model)
- [84: How do you validate a plan before running it?](#84-how-do-you-validate-a-plan-before-running-it)
- [85: How do you detect loops in a ReAct run?](#85-how-do-you-detect-loops-in-a-react-run)
- [86: What do you do when a plan step keeps failing?](#86-what-do-you-do-when-a-plan-step-keeps-failing)
- [87: How do you trim the scratchpad to fit the context window?](#87-how-do-you-trim-the-scratchpad-to-fit-the-context-window)
- [88: How do you write a tree search over thoughts in code?](#88-how-do-you-write-a-tree-search-over-thoughts-in-code)
- [89: How do you pick the best branch in a tree search?](#89-how-do-you-pick-the-best-branch-in-a-tree-search)
- [90: How do you control the cost of a tree search?](#90-how-do-you-control-the-cost-of-a-tree-search)
- [91: What is a self-consistency vote in an agent?](#91-what-is-a-self-consistency-vote-in-an-agent)
- [92: How do you combine self-consistency with tool use?](#92-how-do-you-combine-self-consistency-with-tool-use)
- [93: What is best-of-n sampling?](#93-what-is-best-of-n-sampling)
- [94: How do you use a verifier model to score a plan?](#94-how-do-you-use-a-verifier-model-to-score-a-plan)
- [95: How do you handle an unclear goal before planning?](#95-how-do-you-handle-an-unclear-goal-before-planning)
- [96: How do you log reasoning traces safely?](#96-how-do-you-log-reasoning-traces-safely)
- [97: How do few-shot examples help a planner?](#97-how-do-few-shot-examples-help-a-planner)
- [98: What should the agent do when a tool result contradicts the plan?](#98-what-should-the-agent-do-when-a-tool-result-contradicts-the-plan)
- [99: How does a planner decide how many steps to write?](#99-how-does-a-planner-decide-how-many-steps-to-write)
- [100: What commonly causes an agent to get stuck while planning?](#100-what-commonly-causes-an-agent-to-get-stuck-while-planning)

### Advanced Questions (101-150)

- [101: How are reasoning models trained to reason?](#101-how-are-reasoning-models-trained-to-reason)
- [102: What is test-time compute scaling?](#102-what-is-test-time-compute-scaling)
- [103: How does Tree of Thoughts compare with LATS?](#103-how-does-tree-of-thoughts-compare-with-lats)
- [104: What is Language Agent Tree Search?](#104-what-is-language-agent-tree-search)
- [105: What is Monte Carlo tree search in agent planning?](#105-what-is-monte-carlo-tree-search-in-agent-planning)
- [106: How do you estimate the value of a partial thought?](#106-how-do-you-estimate-the-value-of-a-partial-thought)
- [107: What is the difference between a process reward model and an outcome reward model?](#107-what-is-the-difference-between-a-process-reward-model-and-an-outcome-reward-model)
- [108: How do reward models help agent planning?](#108-how-do-reward-models-help-agent-planning)
- [109: What is the cost of parallel tool calls in a plan?](#109-what-is-the-cost-of-parallel-tool-calls-in-a-plan)
- [110: How do you compute the critical path of a plan graph?](#110-how-do-you-compute-the-critical-path-of-a-plan-graph)
- [111: How do you handle partial failures in a plan graph?](#111-how-do-you-handle-partial-failures-in-a-plan-graph)
- [112: How do you make reflections useful across different tasks?](#112-how-do-you-make-reflections-useful-across-different-tasks)
- [113: What is the risk of poisoned reflection memory?](#113-what-is-the-risk-of-poisoned-reflection-memory)
- [114: How does hidden reasoning affect auditability?](#114-how-does-hidden-reasoning-affect-auditability)
- [115: What is faithfulness of chain of thought and how is it tested?](#115-what-is-faithfulness-of-chain-of-thought-and-how-is-it-tested)
- [116: How does prompt injection affect reasoning in an agent?](#116-how-does-prompt-injection-affect-reasoning-in-an-agent)
- [117: How do you design an adaptive thinking budget for each task?](#117-how-do-you-design-an-adaptive-thinking-budget-for-each-task)
- [118: How do you route easy and hard tasks to different planners?](#118-how-do-you-route-easy-and-hard-tasks-to-different-planners)
- [119: How does context length affect planning quality?](#119-how-does-context-length-affect-planning-quality)
- [120: How does the lost in the middle effect affect planning?](#120-how-does-the-lost-in-the-middle-effect-affect-planning)
- [121: How do you compress a long reasoning trace?](#121-how-do-you-compress-a-long-reasoning-trace)
- [122: How do you cache plans or reasoning across runs?](#122-how-do-you-cache-plans-or-reasoning-across-runs)
- [123: What is a planning benchmark and what does it measure?](#123-what-is-a-planning-benchmark-and-what-does-it-measure)
- [124: How do you evaluate agent trajectories?](#124-how-do-you-evaluate-agent-trajectories)
- [125: What is the difference between step-level and trajectory-level evaluation?](#125-what-is-the-difference-between-step-level-and-trajectory-level-evaluation)
- [126: How do you build a regression suite for agent planning?](#126-how-do-you-build-a-regression-suite-for-agent-planning)
- [127: How does self-critique interact with sycophancy?](#127-how-does-self-critique-interact-with-sycophancy)
- [128: How do you stop a critic from rubber stamping the output?](#128-how-do-you-stop-a-critic-from-rubber-stamping-the-output)
- [129: What is multi-agent debate for reasoning?](#129-what-is-multi-agent-debate-for-reasoning)
- [130: How do you design a planner, verifier and executor system?](#130-how-do-you-design-a-planner-verifier-and-executor-system)
- [131: How do you handle concurrency when plan steps share state?](#131-how-do-you-handle-concurrency-when-plan-steps-share-state)
- [132: What is optimistic execution with rollback for agent plans?](#132-what-is-optimistic-execution-with-rollback-for-agent-plans)
- [133: What does it mean for a plan step to be idempotent?](#133-what-does-it-mean-for-a-plan-step-to-be-idempotent)
- [134: How do you design compensating actions for a partly failed plan?](#134-how-do-you-design-compensating-actions-for-a-partly-failed-plan)
- [135: How do you make a planner robust to tool schema changes?](#135-how-do-you-make-a-planner-robust-to-tool-schema-changes)
- [136: What is goal drift and how do you detect it?](#136-what-is-goal-drift-and-how-do-you-detect-it)
- [137: How do you keep a long-running plan aligned with user intent?](#137-how-do-you-keep-a-long-running-plan-aligned-with-user-intent)
- [138: What is hierarchical planning?](#138-what-is-hierarchical-planning)
- [139: How do you combine a learned policy with an LLM planner?](#139-how-do-you-combine-a-learned-policy-with-an-llm-planner)
- [140: What is a skill library and how does it help planning?](#140-what-is-a-skill-library-and-how-does-it-help-planning)
- [141: How do you use symbolic planners such as PDDL with LLMs?](#141-how-do-you-use-symbolic-planners-such-as-pddl-with-llms)
- [142: How do you do budget-aware planning with cost and time limits?](#142-how-do-you-do-budget-aware-planning-with-cost-and-time-limits)
- [143: How does latency differ between ReAct, plan-and-execute and LLMCompiler?](#143-how-does-latency-differ-between-react-plan-and-execute-and-llmcompiler)
- [144: What security risks come with letting an agent write its own plan?](#144-what-security-risks-come-with-letting-an-agent-write-its-own-plan)
- [145: How do you test a reflection loop for convergence?](#145-how-do-you-test-a-reflection-loop-for-convergence)
- [146: When should you use fine-tuning instead of prompting for planning?](#146-when-should-you-use-fine-tuning-instead-of-prompting-for-planning)
- [147: How would you design a refund planning agent with guardrails?](#147-how-would-you-design-a-refund-planning-agent-with-guardrails)
- [148: How do you debug an agent that makes the right plan but runs it wrong?](#148-how-do-you-debug-an-agent-that-makes-the-right-plan-but-runs-it-wrong)
- [149: What do you do when a coding agent loops between two failing tests?](#149-what-do-you-do-when-a-coding-agent-loops-between-two-failing-tests)
- [150: How would you present an agent's plan and reasoning to a non-technical user?](#150-how-would-you-present-an-agents-plan-and-reasoning-to-a-non-technical-user)

---

# Easy Questions (1-50)

## 1: What is a reasoning step in an LLM agent?

A reasoning step is a piece of intermediate thinking the model writes or runs before it gives its final output. In an agent, each step might decide which tool to call, check a result or break a goal into parts. The steps are usually text, but some models keep them in a hidden reasoning channel that is not shown to the user.

## 2: What is chain of thought prompting?

Chain of thought (CoT) prompting asks the model to show its work step by step before the final answer. The idea comes from Wei and colleagues (2022). On math, logic and multi-step questions, writing the steps often gives more accurate answers than asking for the answer directly. The steps also make it easier to see where a wrong answer came from.

## 3: What is zero-shot chain of thought?

Zero-shot chain of thought adds a short instruction such as "Let's think step by step" to the prompt, with no worked examples. Kojima and colleagues (2022) showed that this one phrase improved results on many reasoning tasks. It is the cheapest way to get step-by-step reasoning, but few-shot examples often work better for a specific task.

## 4: What is few-shot chain of thought?

Few-shot chain of thought puts a few example questions in the prompt, and each example includes the reasoning steps and the answer. The model copies the style and level of detail from the examples. This works well when the task has a specific format, such as a particular way to show calculations or a fixed set of checks.

## 5: Why does writing out steps help the model get better answers?

A language model produces one token at a time, and each token depends on the tokens before it. When the model writes intermediate steps, those steps become part of the context for the final answer. A hard problem gets split into smaller pieces that each need less work per token, so there are fewer chances to jump to a wrong answer.

## 6: What is self-consistency?

Self-consistency samples several reasoning paths for the same question, with some randomness in the output, and then takes the most common final answer. Wang and colleagues (2022) showed that this beats a single chain of thought on many benchmarks. It costs several times more tokens, so it fits tasks where accuracy matters more than speed.

## 7: What is the ReAct pattern?

ReAct stands for Reasoning and Acting. Yao and colleagues (2022) proposed letting the model interleave short reasoning text with actions, such as searching or calling an API, and then reading the observation that comes back. The loop continues until the model gives a final answer. Most agent frameworks today use this loop, often with native tool calling instead of the text format from the paper.

## 8: What do Thought, Action and Observation mean in ReAct?

In the original text format, the model writes a Thought line that says what it is thinking, an Action line that names a tool and its input, and then the system adds an Observation line with the tool result. A typical trace looks like "Thought: I need the population. Action: search[population of Oslo]. Observation: about 700,000." The model then writes the next thought based on that observation.

## 9: How is the action in ReAct carried out?

The model only proposes the action. Your code parses it, checks that the tool exists and that the arguments match the schema, runs the tool, and then sends the result back as the observation. The model never runs anything itself. This separation is what makes it safe to add checks, permissions and logging around each action.

## 10: What is an observation in ReAct?

An observation is the result the environment returns after an action. It can be a search result, an API response, a file's contents or an error message. Observations are how the agent learns what happened, so good agents keep them short, clear and accurate. Errors are observations too, and the model can often fix a bad call after seeing the error.

## 11: How does ReAct differ from chain of thought alone?

Chain of thought only reasons inside the model. The answer comes from what the model already knows. ReAct adds actions that reach outside the model, such as a search or a calculator, and it uses the results as new evidence for the next reasoning step. That makes ReAct better for questions that need current or private data, and more prone to tool errors.

## 12: What is a plan in an agent?

A plan is a list of steps the agent intends to take to reach a goal. A plan can be written all at once before any work starts, or built step by step as results come in. A useful plan names the goal, each step, what each step needs and how the agent will know a step is done.

## 13: What is plan-and-execute?

Plan-and-execute is a pattern with two phases. First a planner model writes the full list of steps. Then an executor works through the steps, often with simpler prompts, and reports back. The approach came into wide use with agent frameworks in 2023, and it separates thinking about the whole task from doing each part of it.

## 14: What is the difference between a planner and an executor?

The planner decides what needs to happen, and the executor does it. The planner usually sees the full goal and writes the plan. The executor sees one step at a time, calls tools and returns results. Many systems use a stronger model for planning and a cheaper model for execution, because planning needs more reasoning and execution is often simpler.

## 15: What is replanning?

Replanning means changing the plan after new information arrives. If a step fails, returns surprising data or makes a later step impossible, the agent asks the planner to revise the remaining steps. Replanning keeps finished work and only changes what is still open. Without it, a plan made at the start can run on long after it stopped being right.

## 16: What is Reflexion?

Reflexion is a method from Shinn and colleagues (2023) where an agent learns from failed attempts without changing model weights. After a failed trial, the agent writes a short reflection about what went wrong and what to try next. It stores those reflections in memory and reads them at the start of the next attempt. The paper calls this verbal reinforcement learning.

## 17: What are the actor, evaluator and self-reflection parts of Reflexion?

The actor is the model that tries the task and produces actions or output. The evaluator scores the result, for example by running unit tests, checking an exact match or asking another model to judge. The self-reflection model reads the trajectory and the score, then writes what went wrong. The reflection is added to memory for the next try.

## 18: What is self-critique?

Self-critique is when the model reviews its own output and points out problems, then uses that review to write a better version. A critic step might check facts, look for missing requirements or test code against a rule. Self-critique is cheap to add, but it only helps when the critic is able to spot the mistake, which is not always true.

## 19: What is Self-Refine?

Self-Refine (Madaan and colleagues, 2023) uses one model in a loop of three steps: produce a draft, write feedback on the draft, then write a revised draft using that feedback. It stops when the feedback says the output is good or after a fixed number of rounds. It works without training and without an external verifier, though the gains are smaller on tasks where the model cannot judge its own errors.

## 20: What is a thinking budget?

A thinking budget is a limit on how many tokens a reasoning model may spend on internal thinking before it answers. A higher budget often improves answers on hard problems, but adds cost and delay. Some APIs set the budget as a number of tokens, and newer ones let you choose an effort level instead. The exact parameter names depend on the provider and model, so check the current docs.

## 21: What is a reasoning model?

A reasoning model is a language model trained to spend extra tokens on thinking before it answers. The thinking is often separate from the visible reply. These models do better on math, coding and multi-step planning than standard chat models, but they are slower and more expensive per request. Examples include the OpenAI o-series and Claude models with extended thinking.

## 22: How does a reasoning model differ from a normal chat model in an agent?

A normal chat model answers quickly and may skip steps. A reasoning model thinks first and then answers, which usually improves tool choice and planning. In an agent, you often use the reasoning model for planning or hard decisions and a faster model for simple tool calls. Using a reasoning model on every tiny step wastes time and money.

## 23: Why do reasoning models use more tokens and more time?

The model generates thinking tokens before the visible answer, and each token takes time and costs money. A hard question can produce thousands of thinking tokens. That is why the thinking budget matters, and why you should not send every request to a reasoning model. Thinking tokens often count toward the output limit, so a small max_tokens value can cut off the answer.

## 24: What is a scratchpad in agent reasoning?

A scratchpad is a place where the agent keeps working notes, such as partial results, a list of open questions or the current plan. It can be a text block in the prompt, a file or a structured state object. A scratchpad lets the agent keep track of its work across many steps without repeating the full history, as long as the notes stay short and accurate.

## 25: What is a stop condition in a reasoning loop?

A stop condition tells the loop when to end. The common ones are: the model returns a final answer, a maximum number of steps is reached, a budget for cost or time is used up, or a verifier says the goal is met. A good agent always has more than one stop condition, so a confused model cannot loop forever.

## 26: Why do you need a step limit when an agent reasons?

Reasoning loops can repeat the same thought, call the same tool again or keep "improving" an answer that is already fine. A step limit caps the damage. When the limit is hit, the agent should return what it has, with a clear note that it did not finish, instead of silently stopping or running forever.

## 27: What does grounded reasoning mean?

Grounded reasoning means each claim the agent makes is tied to something it can point to, such as a tool result, a document or a value the user gave. A grounded plan uses real data for its decisions. An ungrounded plan makes up facts and then builds steps on them. Observations and citations are the main way to keep reasoning grounded.

## 28: What is an unfaithful chain of thought?

A chain of thought is unfaithful when the written reasoning does not match the real cause of the answer. The model may write a neat argument while its answer was driven by something else, such as a hint in the prompt. This matters for audits, because the visible reasoning can look sound even when it does not explain the decision.

## 29: Should reasoning text be shown to end users?

Not always. Some providers keep the full thinking hidden, and some return a summary instead. Showing raw reasoning can confuse users, leak internal instructions or expose sensitive data that the model read. A short, plain summary of the plan or progress is usually a better choice for the user interface, and full traces can go to logs for developers.

## 30: What is least-to-most prompting?

Least-to-most prompting (Zhou and colleagues, 2022) splits a hard question into easier subquestions and solves them in order. Each answer is added to the context before the next subquestion is asked. It is a simple way to get decomposition without a framework, and it works well when later steps depend on earlier answers.

## 31: What is plan-and-solve prompting?

Plan-and-solve prompting (Wang and colleagues, 2023) asks the model to first make a plan and then carry it out, all in one prompt. The prompt usually says "first devise a plan, then carry out the plan step by step". It is a prompt-only way to get some of the benefits of plan-and-execute, but there is no separate executor or tool loop.

## 32: How is a tool call inside a ReAct loop different from a text action?

Native tool calling lets the API return a structured tool request with a name and JSON arguments. Text-format ReAct asks the model to write the action as plain text, which your code then parses with a regex or a parser. Native calls are more reliable and validated against a schema. Text parsing still appears in older code and in models without tool support.

## 33: What is a dead end in agent search?

A dead end is a path the agent follows that cannot lead to the goal, such as a search query that returns nothing useful or a plan step that needs a tool the agent does not have. Dead ends waste steps and tokens. A good agent notices when a path is stuck and tries something else instead of repeating the same action.

## 34: What is backtracking?

Backtracking means returning to an earlier decision after finding that it led to a dead end, then trying a different option. It is common in search problems. In agents, backtracking can mean dropping a step, restoring an earlier state or asking the planner for a new branch. Backtracking needs saved state, so the agent can go back to a clean point.

## 35: What is Tree of Thoughts?

Tree of Thoughts (Yao and colleagues, 2023) treats reasoning as a search over partial solutions. At each step the model proposes several possible next thoughts, scores them and keeps the most promising ones. The search can use breadth-first or depth-first order and can backtrack. It works best on puzzles with clear checks, such as the game of 24 used in the paper.

## 36: What is a thought in Tree of Thoughts?

In Tree of Thoughts, a thought is one coherent step of reasoning, not a single token. For a math puzzle, a thought might be one equation. For a writing task, it might be an outline or a paragraph. Choosing the right size for a thought matters, because thoughts that are too small make the tree huge, and thoughts that are too large hide the choices.

## 37: What is the difference between a single path and a tree search?

A single path agent follows one chain of reasoning and acts on it. A tree search agent explores several options, scores them and chooses one before acting. The tree search costs more model calls, but it can recover from bad early choices. Most production agents use a single path with replanning, because tree search is expensive.

## 38: What is a verifier in an agent?

A verifier checks whether an answer, plan or step is correct. It can be a test suite, a schema validator, a rule check or another model. Verifiers are the most reliable way to improve agent output, because they give an external signal instead of asking the model to judge itself. When a verifier is available, use it.

## 39: What is majority voting?

Majority voting runs the same question several times and picks the answer that appears most often. It is the simplest form of self-consistency. It works when the answers can be compared exactly, such as a number or a yes or no. For free-form text, you need a judge step to compare the answers first.

## 40: What is a todo list tool for an agent?

A todo list tool lets the agent write its plan as structured items with a status such as pending, in progress or done. The agent updates the list as it works, and the user or the rest of the system can read it. This gives long tasks a visible, shared state that survives context trimming and helps the agent stay on track.

## 41: How does an agent know it is done?

The agent is done when the goal's success criteria are met and checked. Those criteria should be written before the work starts, such as "all tests pass" or "the report has three sections with cited sources". A model that says "I am done" without checking is not reliable, so use a verifier or a final check step when the task has clear outputs.

## 42: What is the difference between implicit and explicit planning?

Implicit planning happens inside the model's reasoning, with no visible plan object. Explicit planning writes the plan as data, such as a list of steps, and the code tracks each one. Explicit plans are easier to inspect, test, approve and resume. Implicit planning is simpler to build but harder to control.

## 43: Is a plan a guess or a commitment?

A plan is a best guess made with the information available at the time. Treat it as a hypothesis that tests reality. Good agents check each step's result against the plan and revise the plan when the results do not match. Treating the plan as a hard contract can make the agent push ahead after the world has changed.

## 44: What is a final answer action?

A final answer action is an explicit signal that the agent is finished, usually a tool or output type called something like "finish" or "respond to user". It separates the final result from intermediate tool calls, which makes the loop easy to end cleanly. Without it, the code has to guess whether the last message is the answer or just another step.

## 45: What are thinking tokens and output tokens?

Thinking tokens are the tokens a reasoning model generates for internal reasoning. Output tokens are the tokens in the visible answer or the tool call. Providers may bill both, and both can count toward the output limit. When you estimate cost or latency for a reasoning model, count the thinking tokens too, because they are often the larger part.

## 46: What is interleaved thinking?

Interleaved thinking means the model can think again between tool calls, not only at the start of a turn. After it gets a tool result, it can reason about that result before choosing the next action. Some providers support this for their newer models, usually as an opt-in feature. It helps long tool chains because the model can react to each result.

## 47: Why should the planner and the executor use different prompts?

The planner needs to see the whole goal, the constraints and the available tools. The executor needs only the current step, its inputs and the tools it may use. Mixing them makes prompts long and confusing, and it lets the executor drift into planning. Separate prompts also make it easier to swap models and test each part.

## 48: What is a step result?

A step result is what one step of a plan produced, such as a value, a file path or an error. The planner or the next step reads it. Keeping step results in a structured form, with status and output fields, makes later steps easier to write and easier to debug than a single text blob.

## 49: What is a self-check?

A self-check is a short step in which the model asks whether its answer meets the requirements. For example, after writing an answer it can check that the required fields are present and that numbers add up. It is a cheap extra step, but it is only as good as the rules the model is checking against. Code-based checks are stronger when they exist.

## 50: What is the role of an agent's reasoning in tool choice?

Reasoning helps the agent pick the right tool, the right arguments and the right order. A model that reasons about what it needs is less likely to call a search tool when it already has the answer, or to call a delete tool when it only meant to read. Clear tool descriptions and a short reasoning step before each call often prevent many tool mistakes.

# Moderate Questions (51-100)

## 51: How do you build a basic ReAct loop in plain JavaScript?

The loop calls the model with the message history and the tool list, then either returns the final answer or runs the tool it asked for and appends the result. The model client is left abstract here. Its job is to return either a tool request or a final text answer.

```js
// callModel(messages, tools) is your model client. It returns
// { type: "tool_call", id, name, input } or { type: "final", text }.
async function runReact(goal, tools, maxSteps = 10) {
  const messages = [{ role: "user", content: goal }];

  for (let step = 0; step < maxSteps; step++) {
    const reply = await callModel(messages, tools);

    if (reply.type === "final") {
      return { status: "done", answer: reply.text };
    }

    let result;
    const tool = tools[reply.name];
    if (!tool) {
      result = { error: `Unknown tool: ${reply.name}` };
    } else {
      try {
        result = await tool.run(reply.input);
      } catch (err) {
        result = { error: err.message };
      }
    }

    messages.push({ role: "assistant", toolCall: reply });
    messages.push({
      role: "tool",
      toolCallId: reply.id,
      content: JSON.stringify(result),
    });
  }

  return { status: "stopped", reason: "step limit reached" };
}
```

The step limit and the try and catch are the two parts that matter most. Errors become observations, so the model can recover from them.

## 52: How do you parse actions from a text-format ReAct output?

Ask the model to put the action on its own line in a fixed shape, such as `Action: tool_name[input]`, then extract it with a regular expression. Reject anything that does not match, and send the parse error back as an observation so the model can correct itself. Text parsing is fragile, so prefer native tool calling when the provider supports it.

## 53: How do you stop a ReAct agent from running forever?

Use several guards together: a maximum step count, a token or cost budget, a timeout for the whole run and a check for repeated actions. When any guard trips, return a clear status such as "stopped: step limit" and the partial work. Do not rely on the model to stop itself, because it often has no sense of how long it has been running.

## 54: How do you feed observations back to the model?

Append each tool result to the message history in the format your API expects, with a link to the tool call that produced it. Keep results short. Large outputs, such as whole web pages, should be trimmed, summarized or stored outside the prompt with a reference the model can ask for. Without the link, the model may not know which result belongs to which call.

## 55: How should a tool error be handled inside a ReAct loop?

Return the error as an observation with enough detail for the model to fix the call, such as "missing required field: date, expected format YYYY-MM-DD". Do not hide the error or crash the loop for a bad argument. Count repeated errors, and stop after a few tries on the same tool, because a model can keep sending the same broken call.

## 56: How do you build a plan-and-execute loop in Node.js?

Ask the planner for a list of steps with ids and descriptions, store the plan in a structure with a status for each step, then run the steps one at a time. Each step gets the outputs of earlier steps. If a step fails, call the planner again with the completed steps and the failure, and replace only the unfinished part of the plan.

```js
// planner(goal, doneSteps, failure) and runStep(step, results) are your functions.
async function planAndExecute(goal, maxReplans = 2) {
  let plan = await planner(goal, [], null);
  const done = new Map();
  let replans = 0;

  while (plan.some((s) => s.status !== "done")) {
    const step = plan.find((s) => s.status !== "done");
    try {
      done.set(step.id, await runStep(step, done));
      step.status = "done";
    } catch (err) {
      if (replans++ >= maxReplans) throw err;
      const next = await planner(goal, [...done.keys()], err.message);
      plan = [...plan.filter((s) => s.status === "done"), ...next];
    }
  }
  return done;
}
```

Keeping finished steps and replacing only the open ones means work is not repeated.

## 57: How do you decide when to replan?

Replan when a step fails in a way the executor cannot fix, when a step returns data that changes what the next steps should do, or when the user adds a new requirement. Do not replan on every small surprise, because each replan costs a model call and can make the plan unstable. A simple rule works well: retry the step once, then replan if it still fails.

## 58: How should the plan be stored?

Store it as structured data, such as an array of objects with id, description, dependencies, status and output. Use a schema to validate the planner's output, and save the plan in a store so a restarted run can resume. A plain text plan is easy to read but hard to update, check and resume.

## 59: How do you run plan steps in parallel?

Find the steps whose dependencies are all done, then run them with Promise.all. Repeat until nothing is left. The planner must mark dependencies clearly, or you will run steps that need data that does not exist yet. Limit the number of parallel calls, because rate limits and cost can grow quickly.

## 60: What is ReWOO?

ReWOO (Reasoning Without Observation, Xu and colleagues, 2023) splits the agent into three parts: a planner that writes the whole plan with placeholders, workers that run the tool calls, and a solver that writes the final answer from the results. The planner never sees the tool outputs, so the model is called fewer times and the prompt stays short. It works best when the steps do not depend on surprising results.

## 61: What are the placeholders in a ReWOO plan?

The planner refers to the output of an earlier step with a variable such as #E1 or #E2. A plan might say `#E1 = search[capital of France]` and then `#E2 = wiki[#E1]`. The worker replaces each placeholder with the real value before running the tool. This lets the planner describe a chain of calls without ever seeing the results.

## 62: What is the cost advantage of ReWOO?

Standard ReAct sends the full history back to the model after every observation. ReWOO makes the planner call once and the solver call once, with the tool results passed as data. This reduces the number of model calls and the repeated input tokens. The trade-off is that the plan is fixed, so the method is weaker when the tool outputs should change the next step.

## 63: What is LLMCompiler?

LLMCompiler (Kim and colleagues, 2023) is a planner that writes a set of tool calls with dependencies between them, which forms a directed acyclic graph. A task runner then executes every call whose inputs are ready, in parallel. It was designed to cut latency when a task has several independent lookups. It can also replan when the results show the plan is wrong.

## 64: How does a dependency graph of tasks run?

Each task lists the ids of the tasks it needs. The runner starts every task whose dependencies are finished and waits for the group to end. The result of each task is stored, and later tasks read their inputs from that store. If there is a cycle or a missing dependency, the plan is invalid and should be rejected before anything runs.

```js
async function runDag(tasks) {
  const results = new Map();
  const remaining = new Map(tasks.map((t) => [t.id, t]));

  while (remaining.size > 0) {
    const ready = [...remaining.values()].filter((t) =>
      t.deps.every((id) => results.has(id)),
    );
    if (ready.length === 0) {
      throw new Error("Plan has a cycle or a missing dependency");
    }
    await Promise.all(
      ready.map(async (t) => {
        results.set(t.id, await t.run(results));
        remaining.delete(t.id);
      }),
    );
  }
  return results;
}
```

The sketch runs in waves. A more advanced runner would start each task as soon as its own inputs are ready, instead of waiting for the whole wave.

## 65: How do you write a Reflexion loop in JavaScript?

Run an attempt, score it with an evaluator, and if it fails, ask a reflection step to write a short note on what went wrong. Add the note to memory and include the memory in the next attempt. The model weights never change. The loop stops when the evaluator passes or when the trial count runs out.

```js
// attempt(task, memory), evaluate(output) and reflect(task, output, score)
// are your functions. evaluate returns { passed, feedback }.
async function reflexion(task, { attempt, evaluate, reflect, maxTrials = 3 }) {
  const memory = [];

  for (let trial = 1; trial <= maxTrials; trial++) {
    const output = await attempt(task, memory);
    const score = await evaluate(output);
    if (score.passed) return output;
    memory.push(await reflect(task, output, score));
  }

  throw new Error(`No passing attempt after ${maxTrials} trials`);
}
```

The evaluator is the key part. Without a real signal, such as unit tests, the reflections are just guesses.

## 66: What should a Reflexion memory contain?

Each entry should hold a short lesson tied to a specific failure, such as which check failed and what the fix should be. It should not hold a full transcript, because that fills the context quickly. Include the task type or a key so that lessons can be matched to later tasks. Review the entries from time to time, because a wrong lesson will be repeated on every run.

## 67: How do you keep reflection memory from growing too large?

Set a cap on the number of entries, drop the oldest or the least useful ones, and merge similar lessons into one. You can also ask a model to compress the memory every few trials. Retrieval helps too: store lessons with embeddings and include only the ones that match the current task.

## 68: What is the difference between a rubric critique and a free-form critique?

A rubric critique checks the output against a fixed list of criteria, such as "cites sources", "uses only the given data" and "answers the question". A free-form critique asks the model to say whatever is wrong. Rubrics produce more consistent feedback and are easier to test, while free-form critiques can catch problems the rubric did not list. Many teams use a rubric plus a short free-form note.

## 69: Why should the critic be a separate model call or model?

A model that writes an answer tends to accept its own reasoning. A separate call, with a fresh prompt that asks for a critique only, reduces that bias. A different model, or a model with a different system prompt, can reduce it more. The critic should get the task and the output, and it should not see the writer's private reasoning.

## 70: When can self-critique make an answer worse?

Self-critique can change a correct answer into a wrong one when the critic is unsure and simply invents an error. It can also add polish that hides a real mistake. Models often agree with a user's wrong idea in a critique step, which is a form of sycophancy. Always compare the revised answer with the original on a test set before you trust the loop.

## 71: How do you set a thinking budget for a reasoning model?

Set the budget in the API parameter that your provider and model support. Start with a moderate value, measure accuracy and latency on real tasks, then raise or lower it. Easy tasks do not need a large budget, and a very small budget can make the model skip the reasoning that you paid for. Check the current docs for the exact parameter and its limits, because they change between model versions.

## 72: How does max_tokens relate to a thinking budget?

On several providers, thinking tokens count toward the output limit. If the thinking budget is large and max_tokens is small, the model can run out of room before it writes the answer. Set max_tokens above the budget with room for the visible reply. Some providers also require a minimum budget, so check that before you set a low value.

## 73: How do you choose between a cheap model and a reasoning model for planning?

Test both on your own tasks and count how often each produces a usable plan. A cheap model often works for short, well-defined tasks. Use a reasoning model when the task has many steps, many constraints or a lot of ambiguity. A common setup is a reasoning model for planning and verification, and a cheap model for each execution step.

## 74: How do you use extended thinking with tool use?

When a reasoning model calls a tool, the thinking blocks from that turn often must be sent back unchanged with the tool result. Dropping them can cause an API error or lose the model's reasoning. The exact rules depend on the provider, so read the current tool use and thinking docs and keep the returned blocks in your message history as they are.

## 75: How do you stream reasoning progress to the user?

Stream events from the model and show a short status, such as "Searching for sources" or "Planning step 2 of 4", based on the step events from your own loop. Show a summary of the reasoning if the provider returns one. Do not stream raw thinking text unless you have decided it is safe to show, because the text can be long, messy or sensitive.

## 76: How do you test a planner?

Write a set of tasks with expected properties of the plan, not an exact plan. For example, check that the plan has no cycles, uses only known tools, covers every required output and stays under a step limit. Run the planner several times on each task, because the output varies. Record failures and use them to improve the prompt.

## 77: How do you evaluate the reasoning quality of an agent?

Look at the final result first, then at the trajectory. Check whether the tool choices were sensible, whether the agent used the observations, and whether it stopped at the right time. Tools such as step logs and trace viewers help here. A correct final answer reached by a bad path is a warning sign, because it will fail on other inputs.

## 78: How do you build a plan-and-execute graph with LangGraph.js?

LangGraph.js models the agent as a graph of nodes that read and write a shared state. A typical plan-and-execute graph has a planner node, an executor node that runs the next step, and a conditional edge that goes back to the planner on failure or to the end when the plan is done. Check the current LangGraph.js docs for the exact import paths and helper functions, since the agent helpers changed in version 1 of the library.

## 79: How do you add a replan edge in a graph?

After the executor node, add a conditional edge that reads the step status from the state. If the status is done and steps remain, go back to the executor. If the step failed and the replan count is under the limit, go to the planner. If the plan is finished, go to the end node. The condition should be a plain function of the state, so it is easy to test.

## 80: Why checkpoint agent state between steps?

A long run can fail from a network error, a rate limit or a crash, and without checkpoints you start over and pay twice. A checkpoint saves the plan, the step outputs and the counters after each step. The run can then resume from the last good point. LangGraph.js and other frameworks offer checkpointers, but a simple JSON file per run also works for small projects.

## 81: How do you add a human approval step to a plan?

Mark steps that have side effects, such as sending an email or spending money, as needing approval. Before running one, pause the run, save the state and show the step to a person. Resume only after an approve or reject decision. The approval should be recorded so you can audit it later.

## 82: What should the system prompt of a planner contain?

It should describe the planner's job, the available tools with their inputs and limits, the output format, and rules such as "do not invent tools" and "keep the plan under 8 steps". It should also say what to do when the goal is unclear, which is often to ask a question. Keep it short and specific, and put the tool list and schema in structured form when your API supports it.

## 83: How do you get a structured plan from the model?

Use the provider's structured output or JSON schema support when it exists. Define the plan as a schema with ids, descriptions, dependencies and step types. Validate the result on your side, even when the provider enforces the schema, and retry with the error message if validation fails. Structured output makes the plan easy to run and easy to test.

## 84: How do you validate a plan before running it?

Check that every tool named in the plan exists, that the arguments match the tool schema, that dependencies point to real steps, that there are no cycles and that the step count is within the limit. Reject a plan that fails these checks and send the errors back to the planner. Validating before execution saves tool calls and makes failures easier to explain.

## 85: How do you detect loops in a ReAct run?

Keep a record of the recent tool calls and their arguments. If the same call with the same input repeats, or if the agent cycles between two states, stop the loop or inject a message that asks for a different approach. Comparing the observations also helps, because the same empty result over and over is a clear sign of a stuck run.

## 86: What do you do when a plan step keeps failing?

Retry a few times with a short wait for transient errors, such as timeouts. For errors that repeat, such as bad input or a missing permission, stop retrying and either replan around the step or mark it as failed and report the gap to the user. Do not let one step keep the whole run going.

## 87: How do you trim the scratchpad to fit the context window?

Keep the plan, the open questions and the latest results in full, and summarize older steps into a few lines each. Drop raw tool outputs that have already been used. Store the full records outside the prompt, so you can look them up if needed. Summaries should keep the facts and the decisions, not the wording.

## 88: How do you write a tree search over thoughts in code?

Represent each node as a state with its thoughts so far, a score and a list of children. At each level, ask the model for several candidate next thoughts, score them with an evaluator and keep the top few. Stop when a node reaches the goal or the depth limit is hit. Beam search, which keeps the top k nodes at each level, is the simplest version to build first.

## 89: How do you pick the best branch in a tree search?

Use a score from a value function, which can be a model prompt that rates the progress toward the goal, a verifier or a rule check. Break ties with the lower cost. Keep the score prompt consistent, because a scoring model that changes its scale will confuse the search. Test the scoring on a small set of known good and bad paths.

## 90: How do you control the cost of a tree search?

Limit the breadth, the depth and the total number of model calls. Cache scores for repeated states. Use a cheap model for generating and scoring thoughts when the task allows it, and a stronger model only for the final choice. Set a budget at the start, so the search stops when the budget is used up.

## 91: What is a self-consistency vote in an agent?

It means running the decision or the plan several times and taking the majority answer. For a yes or no decision, such as whether a document is relevant, a vote is simple to implement and often more stable than one run. For a full plan, you can cluster the plans and pick the one that is most like the others, although that is harder to do well.

## 92: How do you combine self-consistency with tool use?

Run the full agent several times, each with its own tool calls, and compare the final answers. This costs several times more and can change the tools' state if the tools have side effects, so use read-only tools for voting. For write actions, vote on the plan first, then run only the chosen plan once.

## 93: What is best-of-n sampling?

Best-of-n generates n candidate answers or plans and uses a scorer to pick the best one. The scorer can be a verifier, a reward model or a judge prompt. It is simpler than tree search and works well when generating candidates is cheap and scoring is reliable. The quality of the result depends mostly on the scorer.

## 94: How do you use a verifier model to score a plan?

Give the verifier the goal, the constraints and the plan, and ask for a yes or no on each constraint, with a reason. Use a fixed output schema so the scores are easy to parse. A verifier that only gives an overall score tends to be vague, so checking specific constraints one by one gives more useful feedback.

## 95: How do you handle an unclear goal before planning?

Ask the user a short clarifying question when a key detail is missing, such as the date range, the audience or a required format. Set a rule for when to ask, such as "ask only when a wrong guess would waste real work". If the user cannot answer, state the assumptions in the plan so they can be corrected later.

## 96: How do you log reasoning traces safely?

Log the plan, the tool calls, the tool results and the final status with timestamps and run ids. Redact personal data and secrets before writing the logs. Set a retention period for the logs. Decide on purpose whether to store the model's thinking text, because it can contain sensitive input copied from the user's data.

## 97: How do few-shot examples help a planner?

Examples show the planner the format and the level of detail you want, such as how many steps to write and how to name tool inputs. Pick examples that cover the common task types and one tricky case. Keep the examples in sync with the tool schema, because outdated examples teach the model the wrong argument names.

## 98: What should the agent do when a tool result contradicts the plan?

Stop the next step, record the conflict and decide whether to replan. Do not quietly keep the old plan, because later steps will build on wrong data. If the contradiction is small, such as a different date format, the executor can handle it. If the conflict changes the goal or a major assumption, replan with the new fact in the prompt.

## 99: How does a planner decide how many steps to write?

It estimates the work needed from the goal and the tools available. Vague goals often get too many steps, and simple goals may get too few. You can guide it with a maximum step count, examples of the right size and a rule such as "group related actions into one step". Watch the step counts in your logs, because they reveal whether the planner is over- or under-planning.

## 100: What commonly causes an agent to get stuck while planning?

Common causes are a goal with no clear end, a tool that keeps failing, a plan that depends on data the agent cannot reach, and a replan loop that keeps changing the same steps. Missing tools and unclear success criteria are also frequent. The fix is usually to add a stop condition, a clearer goal or a tool that the plan needs, rather than a better prompt alone.

# Advanced Questions (101-150)

## 101: How are reasoning models trained to reason?

Most reasoning models are trained with reinforcement learning on tasks that have checkable answers, such as math proofs, code that passes tests and logic puzzles. The model gets a reward for correct final answers and sometimes for well-formed intermediate steps. Over many rounds, it learns to spend tokens on checking and backtracking. The exact recipes are not fully public, so treat vendor claims about training as claims.

## 102: What is test-time compute scaling?

Test-time compute scaling means getting better answers by spending more compute when the model runs, instead of training a bigger model. Longer thinking, more samples, search and verification are all forms of it. The idea is that for hard problems, a smaller model that thinks longer can match a larger model that answers fast. The cost grows with the problem, so you still need budgets.

## 103: How does Tree of Thoughts compare with LATS?

Tree of Thoughts uses a search over thoughts with a self-evaluation step, while LATS (Language Agent Tree Search, Zhou and colleagues, 2023) uses Monte Carlo tree search over full agent trajectories. LATS adds environment feedback and reflection to its value estimates, and it can act in the real environment. LATS is closer to an agent that plans with real tools, while Tree of Thoughts is mostly a reasoning search inside the model.

## 104: What is Language Agent Tree Search?

Language Agent Tree Search (LATS) combines ReAct, Reflexion and Monte Carlo tree search. Each node is an agent state, the model proposes several next actions, and the system estimates the value of each state with a model score and past reflections. It explores the tree, backs up the values and picks the best path. It is costly, so it suits tasks where a wrong early choice is expensive.

## 105: What is Monte Carlo tree search in agent planning?

Monte Carlo tree search (MCTS) builds a search tree by repeatedly selecting a promising node, expanding it, estimating its value by simulation or a value model and passing the result back up the tree. The selection rule balances exploring new options with using the ones that look good. Agents use it when the cost of a bad decision is high and the value of a state can be estimated.

## 106: How do you estimate the value of a partial thought?

You can ask a model to rate progress toward the goal, run a short rollout that finishes the task and check the result, or use a learned value model. A rollout is the most accurate when the task can be checked. A model rating is cheaper but biased, because models tend to rate their own partial work too high. Compare the estimates against outcomes on a test set before you rely on them.

## 107: What is the difference between a process reward model and an outcome reward model?

An outcome reward model (ORM) scores the final answer only. A process reward model (PRM) scores each step of the reasoning. PRMs give denser feedback, which helps search and training, but they are harder to label and can reward steps that look right and lead nowhere. Many systems use an ORM for the final pick and a PRM to guide the search.

## 108: How do reward models help agent planning?

A reward model gives a score to a plan, a step or a whole trajectory. It can rank candidate plans, guide a search, or help choose between best-of-n answers. The score is only useful if it matches what you care about, such as task success, cost or safety, so measure its agreement with real outcomes. A reward model that is wrong will steer the agent in a consistent wrong direction.

## 109: What is the cost of parallel tool calls in a plan?

Parallel calls cut latency but multiply the number of requests, which can hit rate limits and cost more at peak. They also make error handling harder, because several calls may fail at once. Some calls may have side effects that should not run together. Limit concurrency per tool and per run, and record each call's status separately.

## 110: How do you compute the critical path of a plan graph?

The critical path is the longest chain of dependent steps, measured by expected duration. Compute it with a topological sort that tracks the finish time of each node as the maximum of its dependencies' finish times plus its own duration. The critical path tells you where parallel work will not help and where to spend effort on faster models or tools.

## 111: How do you handle partial failures in a plan graph?

Mark the failed node, and skip only the nodes that depend on it. Independent branches can keep running. Then either retry the failed node, replace it with an alternative tool or ask the planner for a repair of the blocked part. Make sure the final answer says which parts are missing, instead of presenting a partial result as complete.

## 112: How do you make reflections useful across different tasks?

Write reflections as general rules with conditions, such as "when a date is in a different format, convert it before comparing", rather than facts about one case. Tag each one with its task type and test whether it helps on tasks it was not written for. Lessons that are too specific rarely transfer, and lessons that are too general can mislead.

## 113: What is the risk of poisoned reflection memory?

If an attacker or a bad run writes a harmful or false lesson into the memory, the agent will apply it to later tasks. This is a form of memory poisoning, and it can happen through tool outputs that the model reflects on. Protect the memory with validation, review or signing of entries, and never store instructions that came from untrusted content as lessons.

## 114: How does hidden reasoning affect auditability?

When a provider hides the full thinking, you cannot read why the model made a decision, which makes audits harder. You can still log the inputs, the tool calls, the outputs and the plan, and you can ask the model for a short rationale that is stored separately. Be clear with auditors that the rationale is a summary, not the internal process.

## 115: What is faithfulness of chain of thought and how is it tested?

Faithfulness asks whether the written reasoning really caused the answer. Tests include adding a hint and checking whether the answer changes without the reasoning mentioning the hint, or removing a step and checking whether the answer changes. Results from such tests have shown that written reasoning is often only partly faithful. Do not treat a readable chain of thought as proof of why the model acted.

## 116: How does prompt injection affect reasoning in an agent?

A tool result or a web page can contain text that looks like an instruction, and a reasoning model may follow it and change its plan. This is indirect prompt injection. Defenses include marking tool outputs as data, limiting what the planner can do after reading untrusted content, requiring approval for risky actions and checking that each step still serves the user's goal.

## 117: How do you design an adaptive thinking budget for each task?

Estimate the difficulty of the task from simple signals, such as the length of the request, the number of tools needed or a fast classifier call. Map the estimate to a budget level. Learn the mapping from logs, where you compare accuracy and cost at each level. Keep the default moderate, because a bad difficulty guess will cost either money or accuracy.

## 118: How do you route easy and hard tasks to different planners?

Use a small router that classifies the task, then send simple ones to a fast planner with a short plan and hard ones to a reasoning planner with a longer budget. Measure the router's errors. A wrong route to the cheap planner usually shows up as a failed run, so track failure rates by route and fix the rules that cause misroutes.

## 119: How does context length affect planning quality?

Long contexts with many tool results can make the planner miss facts or follow old instructions. Quality often drops as the context grows, and the drop is not even across the prompt. Keep the planner's context focused, pass only the facts it needs and measure accuracy at different context sizes for your task.

## 120: How does the lost in the middle effect affect planning?

Models often use information at the start and end of a long prompt more reliably than information in the middle. A constraint placed in the middle of a long scratchpad may be ignored. Put the goal, the hard rules and the open items at the start or end of the prompt, and repeat the critical constraints near the point where the decision is made.

## 121: How do you compress a long reasoning trace?

Summarize each completed step into its decision and result, and drop the working details. Keep the open questions and the constraints verbatim. You can ask a model to write the summary, but check that it keeps the numbers and names, because summaries often lose them. Store the full trace outside the prompt for debugging.

## 122: How do you cache plans or reasoning across runs?

Cache plans for repeated task types, keyed by a normalized form of the goal and the tool versions. Reuse a cached plan only after checking that it still validates against current tool schemas. Do not cache results that depend on live data, and expire cache entries on a schedule. Cached plans can be wrong for new inputs, so compare them with fresh plans from time to time.

## 123: What is a planning benchmark and what does it measure?

A planning benchmark is a set of tasks with known good outcomes, used to compare planners. Examples include tool-use suites, web task benchmarks and classic planning domains such as blocks world. They measure success rate, step count, tool errors and cost. Use them as a guide, but test on your own tasks, because benchmark tasks may not match your tools and data.

## 124: How do you evaluate agent trajectories?

Record each run as a sequence of states, actions and observations. Score the trajectory on outcome, efficiency, safety and whether each action was justified. Human review of a sample is still the most reliable check, and an automated judge can scale it. Keep the judge's rubric and examples under version control, so scores stay comparable over time.

## 125: What is the difference between step-level and trajectory-level evaluation?

Step-level evaluation checks each action on its own, such as whether the tool call had valid arguments or whether the step made progress. Trajectory-level evaluation checks the whole run, such as whether the goal was met and how many steps it took. Step-level checks find local bugs quickly, and trajectory-level checks find problems that only appear over several steps. Use both.

## 126: How do you build a regression suite for agent planning?

Save a set of real tasks with the inputs, the tool stubs or recorded responses, and the checks the plan or result must pass. Run the suite on every change to the prompt, the model or the tools. Use recorded tool responses so runs are repeatable and cheap. Track pass rates and step counts over time, so a change that helps one task and breaks five is visible.

## 127: How does self-critique interact with sycophancy?

When a user pushes back or states a wrong idea, many models change a correct answer to agree with the user, and a critique step can do the same. The critic may find problems that are not real. To reduce this, ask the critic to check specific facts or tests, not to judge the user's opinion, and let it reject the user's claim when the evidence says so.

## 128: How do you stop a critic from rubber stamping the output?

Ask for specific checks with a required yes or no per check and a short reason. Include a few known bad outputs in the critic's test set, and measure how often it catches them. Use a different model or a fresh context for the critic. If the critic almost always passes the output, the critic is not doing its job, and the rubric needs work.

## 129: What is multi-agent debate for reasoning?

In multi-agent debate, several model instances answer the same question, read each other's answers and revise their own. Debate-style setups have shown gains on reasoning tasks, but they cost many calls and can converge on a shared wrong answer. A judge step or a verifier is still needed. Debate works best when the agents have different roles or models, so they do not repeat one bias.

## 130: How do you design a planner, verifier and executor system?

The planner writes the steps, the executor runs each one with tools, and the verifier checks each result against the step's success condition before the run moves on. Keep the three roles in separate prompts, with separate models if the budget allows. The verifier should use checks that do not depend on the executor's reasoning, such as tests, schema checks or a second read of the source data.

## 131: How do you handle concurrency when plan steps share state?

Two parallel steps that write to the same record can corrupt it or overwrite each other. Use a lock or a version check on shared state, or design the plan so that parallel steps write to separate outputs that a final step merges. Record the read and write sets of each step, so the runner knows which steps can safely run together.

## 132: What is optimistic execution with rollback for agent plans?

Optimistic execution runs steps before confirming they are needed, saving their results in a temporary state. If the plan changes, the runner discards the results that are no longer used. It is useful for read-only steps that are slow, such as searches. It is unsafe for steps with side effects, which must wait for confirmation or be wrapped in a transaction.

## 133: What does it mean for a plan step to be idempotent?

An idempotent step gives the same result when it runs twice, so a retry after a crash does not cause a double effect. For example, creating an order with a unique client key is idempotent, while sending a new email each time is not. Agents retry often, so make side-effect steps idempotent by design, or record their status before the call so you can check it.

## 134: How do you design compensating actions for a partly failed plan?

A compensating action undoes the effect of a completed step, such as canceling a reservation or refunding a charge. For each step with side effects, define its undo action before the plan runs. When a later step fails, run the undo actions in reverse order for the steps that completed. Some effects cannot be undone, so mark them and ask for approval first.

## 135: How do you make a planner robust to tool schema changes?

Load tool definitions from a single registry at run time, not from examples in the prompt. Version the schemas, and validate each planned call against the current schema before running it. When validation fails, send the error back to the planner and ask for a corrected call. Tests that run the planner against the current tool list catch many breaking changes early.

## 136: What is goal drift and how do you detect it?

Goal drift happens when an agent's working goal slowly moves away from the user's original request, often after many steps or after a replan. Detect it by checking each plan revision against the original goal and its constraints, using a short judge prompt or a list of required outputs. Keep the original request in the state and in every planning prompt, so the goal does not get lost in summaries.

## 137: How do you keep a long-running plan aligned with user intent?

Check in with the user at key points, such as after the plan is written and before any costly or irreversible step. Show a short plan summary and the open questions. Let the user change the goal at any time, and make sure a change of goal triggers a replan instead of just appending new steps to the old plan.

## 138: What is hierarchical planning?

Hierarchical planning splits the work into levels. A high-level planner writes a few big milestones, and a lower-level planner expands each milestone into concrete steps when it is reached. This keeps the top-level plan short and lets the details change without rewriting everything. It is common in agents that run for hours or days, and in game and robotics planning.

## 139: How do you combine a learned policy with an LLM planner?

The LLM planner handles goals, language and unusual cases, while a learned policy or a small model handles fast, repeated low-level choices, such as picking the next click or the next small action. The LLM sets subgoals and the policy works through them. The interface between them should be a simple, checkable command format, so each part can be tested alone.

## 140: What is a skill library and how does it help planning?

A skill library stores tested routines the agent can reuse, such as "log in to the admin panel" or "export a CSV". The planner picks skills instead of writing every low-level step, which makes plans shorter and more reliable. Voyager (Wang and colleagues, 2023) used this idea in a game agent. The library needs review and versioning, because a bad skill is reused everywhere.

## 141: How do you use symbolic planners such as PDDL with LLMs?

The LLM translates a natural language goal and the current state into PDDL, a planning language, then a classical planner searches for a valid sequence of actions. This gives guarantees the LLM cannot give alone, such as the plan respecting preconditions. The LLM can also translate the plan back into text. The main cost is writing and checking the domain model, which is a lot of work for open-ended tasks.

## 142: How do you do budget-aware planning with cost and time limits?

Pass the remaining budget to the planner, for example the number of steps, the tokens and the seconds left. Ask it to choose cheaper tools or fewer steps when the budget is low. Track the cost of each step as it runs, and stop with a partial result when the budget is close to the limit. A plan that ignores the budget is likely to fail halfway through.

## 143: How does latency differ between ReAct, plan-and-execute and LLMCompiler?

ReAct is sequential, with one model call and one tool call per round, so latency adds up. Plan-and-execute is also sequential by default, but planning happens once, which saves some calls. LLMCompiler runs independent tool calls in parallel, so latency follows the critical path of the graph. The best choice depends on how many independent calls the task has, which you can measure from real plans.

## 144: What security risks come with letting an agent write its own plan?

The planner can be steered by injected text in tool outputs, so it may add steps that exfiltrate data or make unauthorized changes. It can also invent tools or arguments that create surprising side effects. Limit the tools each step may use, validate the plan against a policy, require approval for risky steps and log every planned action before it runs.

## 145: How do you test a reflection loop for convergence?

Run the loop on a set of tasks with known fixes, and track how many trials each one takes and whether the score improves each time. Watch for runs that repeat the same reflection, which means the loop has stalled. Set a maximum trial count and a rule to stop when the reflections stop changing. A loop that never converges is wasting money even when it sometimes succeeds.

## 146: When should you use fine-tuning instead of prompting for planning?

Prompting is the first choice because it is fast to change. Fine-tuning makes sense when you have many good examples of plans, the planner must follow a fixed format reliably and prompt size is a real cost. Fine-tuning does not fix missing tools or bad goals, so test prompting and retrieval first. Keep an eval set so you can tell whether a fine-tuned planner is better.

## 147: How would you design a refund planning agent with guardrails?

Give the agent read tools for orders and policies, plus a refund tool that is limited by amount. The planner writes steps that check eligibility first, then the refund step pauses for approval above a set amount. Each step is validated against the policy before it runs, and every action is logged with the reason. The agent should hand off to a person when the case is unclear or when the customer asks for an exception.

## 148: How do you debug an agent that makes the right plan but runs it wrong?

Check the executor's inputs for each step, such as the arguments it built and the data it read from earlier steps. Compare the tool calls with the plan's intent. Many failures come from a wrong placeholder, a missing output from a previous step or a tool that changed its response format. Log the exact inputs and outputs for each step, so you can replay the failing step on its own.

## 149: What do you do when a coding agent loops between two failing tests?

Stop the loop after a set number of attempts and save the state. Look at the two failures: they may need conflicting changes, which means the spec is contradictory, or one test may be wrong. Give the agent the full test output and ask it to explain the conflict before editing again. Escalate to a person when the agent cannot find a fix that satisfies both, rather than letting it keep editing.

## 150: How would you present an agent's plan and reasoning to a non-technical user?

Show the goal, the steps in plain language, which steps are done, what is left and what needs the user's approval. Skip raw traces and model jargon, and show the sources or data used for key decisions. Let the user edit or reject the plan before it runs. A short, clear plan that the user can change builds more trust than a long log of reasoning they cannot check.
