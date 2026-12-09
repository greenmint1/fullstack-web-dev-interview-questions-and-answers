# Claude Agent SDK Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about the Claude Agent SDK: 50 easy, 50 moderate and 50 advanced. The answers target the TypeScript package `@anthropic-ai/claude-agent-sdk` in the 0.3.x line, with Python notes where the API differs. Model IDs come from the Claude 5 family (`claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Claude Agent SDK?](#1-what-is-the-claude-agent-sdk)
- [2: How is the Agent SDK different from the Anthropic Messages API client?](#2-how-is-the-agent-sdk-different-from-the-anthropic-messages-api-client)
- [3: How do you install the TypeScript and Python packages?](#3-how-do-you-install-the-typescript-and-python-packages)
- [4: What does the query() function do?](#4-what-does-the-query-function-do)
- [5: What is the Python version of query()?](#5-what-is-the-python-version-of-query)
- [6: What kinds of messages does query() yield?](#6-what-kinds-of-messages-does-query-yield)
- [7: How do you get the session ID for a run?](#7-how-do-you-get-the-session-id-for-a-run)
- [8: What is the result message and how do you read the final answer?](#8-what-is-the-result-message-and-how-do-you-read-the-final-answer)
- [9: What are the result subtypes?](#9-what-are-the-result-subtypes)
- [10: What is the maxTurns option?](#10-what-is-the-maxturns-option)
- [11: What is the maxBudgetUsd option?](#11-what-is-the-maxbudgetusd-option)
- [12: What is the model option?](#12-what-is-the-model-option)
- [13: What is the cwd option?](#13-what-is-the-cwd-option)
- [14: What are the built-in tools in the Agent SDK?](#14-what-are-the-built-in-tools-in-the-agent-sdk)
- [15: What does allowedTools do?](#15-what-does-allowedtools-do)
- [16: What does disallowedTools do?](#16-what-does-disallowedtools-do)
- [17: How do you make an agent read-only?](#17-how-do-you-make-an-agent-read-only)
- [18: What are the permission modes?](#18-what-are-the-permission-modes)
- [19: What does the bypassPermissions mode do, and when should you avoid it?](#19-what-does-the-bypasspermissions-mode-do-and-when-should-you-avoid-it)
- [20: What does the plan permission mode do?](#20-what-does-the-plan-permission-mode-do)
- [21: What is systemPrompt?](#21-what-is-systemprompt)
- [22: What is the difference between a custom system prompt and the claude_code preset?](#22-what-is-the-difference-between-a-custom-system-prompt-and-the-claude_code-preset)
- [23: What are settingSources?](#23-what-are-settingsources)
- [24: Does the SDK read CLAUDE.md files automatically?](#24-does-the-sdk-read-claudemd-files-automatically)
- [25: What is a hook in the Agent SDK?](#25-what-is-a-hook-in-the-agent-sdk)
- [26: What are the common hook events?](#26-what-are-the-common-hook-events)
- [27: How do you block a tool call with a hook?](#27-how-do-you-block-a-tool-call-with-a-hook)
- [28: What is a custom tool in the Agent SDK?](#28-what-is-a-custom-tool-in-the-agent-sdk)
- [29: How do you define a custom tool in TypeScript?](#29-how-do-you-define-a-custom-tool-in-typescript)
- [30: How are custom MCP tool names formed?](#30-how-are-custom-mcp-tool-names-formed)
- [31: What does createSdkMcpServer do?](#31-what-does-createsdkmcpserver-do)
- [32: What is the Python decorator for custom tools?](#32-what-is-the-python-decorator-for-custom-tools)
- [33: What are subagents?](#33-what-are-subagents)
- [34: How do you define a subagent?](#34-how-do-you-define-a-subagent)
- [35: Why use a subagent instead of one long prompt?](#35-why-use-a-subagent-instead-of-one-long-prompt)
- [36: What is a session in the Agent SDK?](#36-what-is-a-session-in-the-agent-sdk)
- [37: How do you resume a session?](#37-how-do-you-resume-a-session)
- [38: What is the difference between resume and continue?](#38-what-is-the-difference-between-resume-and-continue)
- [39: What is streaming input mode?](#39-what-is-streaming-input-mode)
- [40: What is the Query object?](#40-what-is-the-query-object)
- [41: How do you stop a run that is in progress?](#41-how-do-you-stop-a-run-that-is-in-progress)
- [42: How do you read usage and cost?](#42-how-do-you-read-usage-and-cost)
- [43: Does the SDK use the same tools as Claude Code?](#43-does-the-sdk-use-the-same-tools-as-claude-code)
- [44: What is the difference between the Agent SDK and the Claude Code CLI?](#44-what-is-the-difference-between-the-agent-sdk-and-the-claude-code-cli)
- [45: Can the SDK use MCP servers?](#45-can-the-sdk-use-mcp-servers)
- [46: What are skills in the Agent SDK?](#46-what-are-skills-in-the-agent-sdk)
- [47: What is the difference between a skill and a subagent?](#47-what-is-the-difference-between-a-skill-and-a-subagent)
- [48: Can you change the model for one subagent?](#48-can-you-change-the-model-for-one-subagent)
- [49: What is the main reason to use the Agent SDK instead of calling the API directly?](#49-what-is-the-main-reason-to-use-the-agent-sdk-instead-of-calling-the-api-directly)
- [50: What should you check before you run an agent in production?](#50-what-should-you-check-before-you-run-an-agent-in-production)

### Moderate Questions (51-100)

- [51: How do you stream partial text as Claude writes it?](#51-how-do-you-stream-partial-text-as-claude-writes-it)
- [52: How do you pass images or files in a prompt?](#52-how-do-you-pass-images-or-files-in-a-prompt)
- [53: How do you let a human approve tool calls with canUseTool?](#53-how-do-you-let-a-human-approve-tool-calls-with-canusetool)
- [54: What is the difference between canUseTool and a PreToolUse hook?](#54-what-is-the-difference-between-canusetool-and-a-pretooluse-hook)
- [55: What is the evaluation order for tool permissions?](#55-what-is-the-evaluation-order-for-tool-permissions)
- [56: How do permission rules work in settings files?](#56-how-do-permission-rules-work-in-settings-files)
- [57: How do you change the permission mode during a run?](#57-how-do-you-change-the-permission-mode-during-a-run)
- [58: How do you change the model during a run?](#58-how-do-you-change-the-model-during-a-run)
- [59: What is the difference between disallowedTools and deny rules in a permission mode?](#59-what-is-the-difference-between-disallowedtools-and-deny-rules-in-a-permission-mode)
- [60: How do you add an MCP server that runs as a separate process?](#60-how-do-you-add-an-mcp-server-that-runs-as-a-separate-process)
- [61: Why should you prefer a CLI over an MCP server when one exists?](#61-why-should-you-prefer-a-cli-over-an-mcp-server-when-one-exists)
- [62: How do you control what a custom MCP tool returns?](#62-how-do-you-control-what-a-custom-mcp-tool-returns)
- [63: How do you report a tool error back to Claude?](#63-how-do-you-report-a-tool-error-back-to-claude)
- [64: How do you pass secrets to tools without putting them in prompts?](#64-how-do-you-pass-secrets-to-tools-without-putting-them-in-prompts)
- [65: What is the cost of a long session?](#65-what-is-the-cost-of-a-long-session)
- [66: How do you keep context small in a long agent run?](#66-how-do-you-keep-context-small-in-a-long-agent-run)
- [67: What is context compaction?](#67-what-is-context-compaction)
- [68: What do the PostToolUse hooks let you do?](#68-what-do-the-posttooluse-hooks-let-you-do)
- [69: How do you log every tool call for an audit trail?](#69-how-do-you-log-every-tool-call-for-an-audit-trail)
- [70: How do you run the same agent with different tool sets per user?](#70-how-do-you-run-the-same-agent-with-different-tool-sets-per-user)
- [71: How do you limit what files an agent can touch?](#71-how-do-you-limit-what-files-an-agent-can-touch)
- [72: What is a hook matcher?](#72-what-is-a-hook-matcher)
- [73: What should a hook return to allow a tool call?](#73-what-should-a-hook-return-to-allow-a-tool-call)
- [74: How do you change tool input in a hook?](#74-how-do-you-change-tool-input-in-a-hook)
- [75: How do you handle a subagent's result in the main agent?](#75-how-do-you-handle-a-subagents-result-in-the-main-agent)
- [76: How do you stop a subagent from running forever?](#76-how-do-you-stop-a-subagent-from-running-forever)
- [77: How do you pick a model for each subagent?](#77-how-do-you-pick-a-model-for-each-subagent)
- [78: How do you run multiple agents at the same time?](#78-how-do-you-run-multiple-agents-at-the-same-time)
- [79: Why should parallel agents use separate working copies?](#79-why-should-parallel-agents-use-separate-working-copies)
- [80: How does the SDK handle rate limits and API errors?](#80-how-does-the-sdk-handle-rate-limits-and-api-errors)
- [81: How do you test an agent?](#81-how-do-you-test-an-agent)
- [82: How do you mock a custom tool in tests?](#82-how-do-you-mock-a-custom-tool-in-tests)
- [83: How do you debug why the agent did something?](#83-how-do-you-debug-why-the-agent-did-something)
- [84: What does setting thinking do?](#84-what-does-setting-thinking-do)
- [85: How do you set environment variables for the agent's commands?](#85-how-do-you-set-environment-variables-for-the-agents-commands)
- [86: How do you get the list of skills or slash commands the agent has?](#86-how-do-you-get-the-list-of-skills-or-slash-commands-the-agent-has)
- [87: What is forkSession used for?](#87-what-is-forksession-used-for)
- [88: How do you list and read past sessions?](#88-how-do-you-list-and-read-past-sessions)
- [89: How do you use the SDK in a web server?](#89-how-do-you-use-the-sdk-in-a-web-server)
- [90: How do you handle a long-running task that takes minutes?](#90-how-do-you-handle-a-long-running-task-that-takes-minutes)
- [91: Can you use the Agent SDK inside a GitHub Action?](#91-can-you-use-the-agent-sdk-inside-a-github-action)
- [92: How should you handle secrets in a GitHub Action?](#92-how-should-you-handle-secrets-in-a-github-action)
- [93: What is the difference between the TypeScript and Python packages?](#93-what-is-the-difference-between-the-typescript-and-python-packages)
- [94: How do you use Python hooks?](#94-how-do-you-use-python-hooks)
- [95: What is the Bedrock or Vertex setup for the SDK?](#95-what-is-the-bedrock-or-vertex-setup-for-the-sdk)
- [96: How do you choose between the Anthropic API and a cloud provider?](#96-how-do-you-choose-between-the-anthropic-api-and-a-cloud-provider)
- [97: How do you keep a session from growing too large?](#97-how-do-you-keep-a-session-from-growing-too-large)
- [98: How do you use a custom system prompt for a specific project?](#98-how-do-you-use-a-custom-system-prompt-for-a-specific-project)
- [99: How do you stop an agent from editing files outside a folder?](#99-how-do-you-stop-an-agent-from-editing-files-outside-a-folder)
- [100: What should you log for each agent run?](#100-what-should-you-log-for-each-agent-run)

### Advanced Questions (101-150)

- [101: How does the Agent SDK's agent loop differ from a hand-written tool-use loop?](#101-how-does-the-agent-sdks-agent-loop-differ-from-a-hand-written-tool-use-loop)
- [102: How does a run decide to stop?](#102-how-does-a-run-decide-to-stop)
- [103: How does the SDK handle parallel tool calls in one turn?](#103-how-does-the-sdk-handle-parallel-tool-calls-in-one-turn)
- [104: What happens to permission decisions when a session is resumed?](#104-what-happens-to-permission-decisions-when-a-session-is-resumed)
- [105: How would you design a safe multi-tenant agent service?](#105-how-would-you-design-a-safe-multi-tenant-agent-service)
- [106: How do you use the sandbox settings in Claude Code with the SDK?](#106-how-do-you-use-the-sandbox-settings-in-claude-code-with-the-sdk)
- [107: Why is prompt injection a serious risk for SDK agents?](#107-why-is-prompt-injection-a-serious-risk-for-sdk-agents)
- [108: How do you protect credentials from an agent that can run Bash?](#108-how-do-you-protect-credentials-from-an-agent-that-can-run-bash)
- [109: How does the SDK interact with prompt caching?](#109-how-does-the-sdk-interact-with-prompt-caching)
- [110: What does changing the tool list mid-session cost?](#110-what-does-changing-the-tool-list-mid-session-cost)
- [111: How do you measure the cost per task accurately?](#111-how-do-you-measure-the-cost-per-task-accurately)
- [112: What affects the latency of a run?](#112-what-affects-the-latency-of-a-run)
- [113: How do you design tools that work well for an agent?](#113-how-do-you-design-tools-that-work-well-for-an-agent)
- [114: How do you version custom tools that other teams depend on?](#114-how-do-you-version-custom-tools-that-other-teams-depend-on)
- [115: How do you test hook behavior?](#115-how-do-you-test-hook-behavior)
- [116: What is the risk of matchers that are too broad?](#116-what-is-the-risk-of-matchers-that-are-too-broad)
- [117: How do you handle a hook that throws an error?](#117-how-do-you-handle-a-hook-that-throws-an-error)
- [118: How do you coordinate a main agent and several subagents on one task?](#118-how-do-you-coordinate-a-main-agent-and-several-subagents-on-one-task)
- [119: How does the SDK relate to the Model Context Protocol?](#119-how-does-the-sdk-relate-to-the-model-context-protocol)
- [120: How do you expose a resource (not a tool) to the agent?](#120-how-do-you-expose-a-resource-not-a-tool-to-the-agent)
- [121: What is the trade-off between one large agent and many small ones?](#121-what-is-the-trade-off-between-one-large-agent-and-many-small-ones)
- [122: How do you make an agent deterministic enough for production?](#122-how-do-you-make-an-agent-deterministic-enough-for-production)
- [123: How do you enforce a JSON output shape?](#123-how-do-you-enforce-a-json-output-shape)
- [124: How do you handle a session that was created by an older SDK version?](#124-how-do-you-handle-a-session-that-was-created-by-an-older-sdk-version)
- [125: How do you upgrade the Agent SDK safely?](#125-how-do-you-upgrade-the-agent-sdk-safely)
- [126: How would you build a code review agent for pull requests?](#126-how-would-you-build-a-code-review-agent-for-pull-requests)
- [127: How would you design an incident triage agent?](#127-how-would-you-design-an-incident-triage-agent)
- [128: How would you build a long-running refactoring agent?](#128-how-would-you-build-a-long-running-refactoring-agent)
- [129: How do you keep the agent from making repeated mistakes across sessions?](#129-how-do-you-keep-the-agent-from-making-repeated-mistakes-across-sessions)
- [130: What is a skill's role in a production agent?](#130-what-is-a-skills-role-in-a-production-agent)
- [131: How do you ship scripts with a skill safely?](#131-how-do-you-ship-scripts-with-a-skill-safely)
- [132: How do you handle a session that needs human input mid-task?](#132-how-do-you-handle-a-session-that-needs-human-input-mid-task)
- [133: How do you use the Agent SDK with a message queue?](#133-how-do-you-use-the-agent-sdk-with-a-message-queue)
- [134: How do you handle a crash in the middle of a run?](#134-how-do-you-handle-a-crash-in-the-middle-of-a-run)
- [135: What is the risk of a hook that sends data to an external service?](#135-what-is-the-risk-of-a-hook-that-sends-data-to-an-external-service)
- [136: How do you rate-limit tool calls?](#136-how-do-you-rate-limit-tool-calls)
- [137: How do you use the Agent SDK with a database safely?](#137-how-do-you-use-the-agent-sdk-with-a-database-safely)
- [138: What is the trade-off of in-process MCP servers compared with stdio servers?](#138-what-is-the-trade-off-of-in-process-mcp-servers-compared-with-stdio-servers)
- [139: How do you handle tools that are slow?](#139-how-do-you-handle-tools-that-are-slow)
- [140: How do you design a hook order for a complex policy?](#140-how-do-you-design-a-hook-order-for-a-complex-policy)
- [141: What is the difference between setting permissions in the settings files and in SDK options?](#141-what-is-the-difference-between-setting-permissions-in-the-settings-files-and-in-sdk-options)
- [142: How do you verify that a sandbox is working?](#142-how-do-you-verify-that-a-sandbox-is-working)
- [143: How do you pick between the Agent SDK and a workflow engine?](#143-how-do-you-pick-between-the-agent-sdk-and-a-workflow-engine)
- [144: How do you evaluate agent quality over time?](#144-how-do-you-evaluate-agent-quality-over-time)
- [145: How do you use the Agent SDK for a data pipeline?](#145-how-do-you-use-the-agent-sdk-for-a-data-pipeline)
- [146: What are the main security risks of giving an agent shell access?](#146-what-are-the-main-security-risks-of-giving-an-agent-shell-access)
- [147: How do you design for cost control across many users?](#147-how-do-you-design-for-cost-control-across-many-users)
- [148: How do you handle a model upgrade in an agent service?](#148-how-do-you-handle-a-model-upgrade-in-an-agent-service)
- [149: What does a good answer to "how would you host an agent?" include?](#149-what-does-a-good-answer-to-how-would-you-host-an-agent-include)
- [150: What is the most important thing to remember about the Agent SDK in production?](#150-what-is-the-most-important-thing-to-remember-about-the-agent-sdk-in-production)

---

# Easy Questions (1-50)

## 1: What is the Claude Agent SDK?

The Claude Agent SDK is a library from Anthropic that gives your code the same agent loop, built-in tools, permission system and context handling that power Claude Code. You call `query()` with a prompt, and the SDK lets Claude read files, run commands, edit code and call your own tools until the task finishes. It is useful when you want to build an agent into your own app or pipeline, not just use the Claude Code terminal tool.

## 2: How is the Agent SDK different from the Anthropic Messages API client?

The Messages API (`client.messages.create`) sends one request and returns one model response. Any tool execution and looping is your job. The Agent SDK runs the whole loop for you: it calls the model, executes the built-in tools or your tools, feeds results back, and repeats until the model stops. You get a stream of messages instead of a single response.

## 3: How do you install the TypeScript and Python packages?

For TypeScript, run `npm install @anthropic-ai/claude-agent-sdk`. For Python, run `pip install claude-agent-sdk`. Both packages need an Anthropic API key, usually set in the `ANTHROPIC_API_KEY` environment variable. Cloud providers can be used instead through their own environment variables, such as `CLAUDE_CODE_USE_BEDROCK` or `CLAUDE_CODE_USE_VERTEX`.

## 4: What does the query() function do?

`query()` starts an agent run and returns an object you can iterate with `for await`. You pass a `prompt` and an optional `options` object. The SDK streams back messages as the agent works, including assistant text, tool calls, tool results and a final result message.

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Summarize the README in this folder",
  options: { model: "claude-sonnet-5-5", maxTurns: 5 },
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

## 5: What is the Python version of query()?

In Python, `query` is an async function that yields messages, so you consume it with `async for` inside an `async def`. Options go in a `ClaudeAgentOptions` object instead of a plain dict.

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    options = ClaudeAgentOptions(model="claude-sonnet-5-5", max_turns=5)
    async for message in query(prompt="Summarize the README", options=options):
        print(message)

asyncio.run(main())
```

## 6: What kinds of messages does query() yield?

The stream contains several message types. A `system` message with subtype `init` comes first and carries the session ID. `assistant` messages hold Claude's text and tool calls. `user` messages carry tool results. A final `result` message says how the run ended, with the final text, cost and usage. Partial token-level events appear only when you set `includePartialMessages`.

## 7: How do you get the session ID for a run?

Read it from the `system` message with subtype `init` at the start of the stream. Save it if you want to resume the conversation later with the `resume` option. Each result message also includes the `session_id`.

## 8: What is the result message and how do you read the final answer?

The result message is the last message in the stream. Check `message.type === "result"`, then read `message.result` when `message.subtype` is `"success"`. Other subtypes report that something stopped the run, such as hitting the turn limit or the budget limit.

## 9: What are the result subtypes?

The common ones are `success`, `error_max_turns` (the run hit `maxTurns`), `error_max_budget_usd` (the run hit `maxBudgetUsd`) and `error_during_execution` (an error stopped the run). Always handle the non-success cases, because a run can stop before Claude gives a final answer.

## 10: What is the maxTurns option?

`maxTurns` limits how many agent turns a run can take. A turn is one model call and the tool calls that follow it. It protects you from runaway loops and runaway costs. When the limit is hit, the result subtype is `error_max_turns`.

## 11: What is the maxBudgetUsd option?

`maxBudgetUsd` sets a spending cap in US dollars for one run. The SDK stops the run when the estimated cost goes past the cap. It is a guard rail, not an exact billing tool, so keep a separate budget alert in your cloud account.

## 12: What is the model option?

`model` picks the Claude model for the run, for example `claude-sonnet-5-5`, `claude-opus-5-5` or `claude-haiku-5-5`. If you leave it out, the SDK uses the default model from the CLI. Set it explicitly in production so an upgrade of the default does not change your output.

## 13: What is the cwd option?

`cwd` sets the working directory the agent uses for file operations and relative paths. Built-in tools like Read, Write and Bash work relative to this folder. Set it to the project you want the agent to work on, and do not point it at a home folder you did not intend to expose.

## 14: What are the built-in tools in the Agent SDK?

The SDK ships with tools the agent can call without you writing code. The main ones are `Read`, `Write`, `Edit`, `Bash`, `Glob`, `Grep`, `WebSearch`, `WebFetch`, `NotebookEdit`, and the subagent tool (named `Agent` in recent releases and `Task` in older ones). `TodoWrite` tracks task lists in the same way. Which tools are on depends on your options and the permission settings.

## 15: What does allowedTools do?

`allowedTools` is a list of tool names that run without asking for permission. It is an auto-approve list. It does not limit which tools exist. A tool that is not on the list can still run if the permission mode or a `canUseTool` callback approves it.

```typescript
options: {
  allowedTools: ["Read", "Glob", "Grep"],
}
```

## 16: What does disallowedTools do?

`disallowedTools` blocks the listed tools. The agent cannot call them, even if a permission mode would otherwise allow them. Use it to take away dangerous tools like `Bash` for a read-only review agent.

## 17: How do you make an agent read-only?

Use a read-only tool list and a restrictive permission setup. Pass `allowedTools: ["Read", "Glob", "Grep"]`, add `disallowedTools: ["Write", "Edit", "Bash"]`, and keep the default permission mode so anything else is denied or asked about. This is simpler to reason about than trusting the model to avoid writes.

## 18: What are the permission modes?

`permissionMode` sets the default way the SDK handles tool permission requests. The values are `default`, `acceptEdits` (auto-accepts file edits), `plan` (Claude plans but does not run changes), `auto` (a classifier decides) and `bypassPermissions` (skips prompts). Start with `default` and only loosen it when you know the risk.

## 19: What does the bypassPermissions mode do, and when should you avoid it?

`bypassPermissions` runs tools without asking. It is handy in trusted automation or in a locked-down container. Do not use it when the prompt comes from untrusted users, because a prompt injection can then run commands with no check. Pair it with a sandbox if you use it.

## 20: What does the plan permission mode do?

In `plan` mode, Claude reads the code and writes a plan but does not make changes. It is a good first step for a human to review before the agent edits anything. You can switch out of it later with `setPermissionMode` in streaming input mode.

## 21: What is systemPrompt?

`systemPrompt` sets the instructions Claude follows for the whole run. You can pass a string for a custom prompt. You can also pass `{ type: "preset", preset: "claude_code", append: "..." }` to use the Claude Code system prompt and add your own text at the end. When it is left out, the run uses a minimal prompt.

## 22: What is the difference between a custom system prompt and the claude_code preset?

A custom string replaces the instructions completely, so you write everything. The `claude_code` preset keeps the tested instructions that Claude Code uses for coding work, and `append` adds your rules to them. Use the preset when you build a coding agent, and a custom string for a narrow task like classifying tickets.

## 23: What are settingSources?

`settingSources` controls which configuration files the SDK loads. The values are `"user"` (your home folder settings), `"project"` (the shared project settings, including `CLAUDE.md` and `.claude/settings.json`) and `"local"` (the uncommitted local settings). Choose the sources on purpose, because loading project settings can change how the agent behaves.

## 24: Does the SDK read CLAUDE.md files automatically?

It depends on `settingSources`. When `"project"` is included, the SDK loads `CLAUDE.md` files from the project, so project memory and instructions apply. If you do not include the project source, those instructions are not loaded. Put the instructions in `systemPrompt` if you need them to apply no matter what the settings say.

## 25: What is a hook in the Agent SDK?

A hook is a function your code runs at a fixed point in the agent loop, such as before a tool runs or after it finishes. Hooks run in your process, so you can log, block or change tool calls. They are registered in the `hooks` option, keyed by event name.

## 26: What are the common hook events?

The main events are `PreToolUse` (before a tool runs), `PostToolUse` (after a tool returns), `UserPromptSubmit` (when a prompt is sent), `Stop` (when the agent finishes), `SubagentStop` (when a subagent finishes), `SessionStart` and `SessionEnd`. Check the reference for the exact list in your version before you rely on a less common event.

## 27: How do you block a tool call with a hook?

In a `PreToolUse` hook, return an object with `hookSpecificOutput` set to `permissionDecision: "deny"` and a reason. The tool does not run, and Claude sees the reason. Use the `matcher` field to limit the hook to certain tools, such as `"Bash"`.

```typescript
const blockRm = async (input) => {
  const command = String(input.tool_input?.command ?? "");
  if (command.includes("rm -rf")) {
    return {
      hookSpecificOutput: {
        hookEventName: "PreToolUse",
        permissionDecision: "deny",
        permissionDecisionReason: "rm -rf is not allowed",
      },
    };
  }
  return {};
};

options: {
  hooks: { PreToolUse: [{ matcher: "Bash", hooks: [blockRm] }] },
}
```

## 28: What is a custom tool in the Agent SDK?

A custom tool is a function you write in your app that the agent can call, like `get_weather` or `lookup_order`. You define it with the `tool()` helper and a schema for its input, then expose it through an in-process MCP server created by `createSdkMcpServer()`. The agent sees it as a normal tool.

## 29: How do you define a custom tool in TypeScript?

Use `tool(name, description, zodShape, handler)` and return a `content` array. The schema is a Zod shape, so the input is checked before your handler runs.

```typescript
import {
  tool,
  createSdkMcpServer,
  query,
} from "@anthropic-ai/claude-agent-sdk";
import { z } from "zod";

const getWeather = tool(
  "get_weather",
  "Get the current weather for a city",
  { city: z.string() },
  async ({ city }) => ({
    content: [{ type: "text", text: `Sunny in ${city}` }],
  }),
);

const weather = createSdkMcpServer({
  name: "weather",
  version: "1.0.0",
  tools: [getWeather],
});

query({
  prompt: "What is the weather in Tbilisi?",
  options: {
    mcpServers: { weather },
    allowedTools: ["mcp__weather__get_weather"],
  },
});
```

## 30: How are custom MCP tool names formed?

The full name is `mcp__<server>__<tool>`. For a tool named `get_weather` in a server called `weather`, the name is `mcp__weather__get_weather`. Use this full name in `allowedTools`, `disallowedTools` and hook matchers.

## 31: What does createSdkMcpServer do?

It creates an MCP server that runs inside your process, so there is no separate server to start. You pass a name, a version and an array of tools. You then add the server to `mcpServers` in the options. This is simpler than running a separate MCP process for tools you own.

## 32: What is the Python decorator for custom tools?

In Python, you use the `@tool` decorator with a name, a description and an input schema. You then wrap the tools with `create_sdk_mcp_server`. The decorator returns a dict with a `content` list, the same shape as the TypeScript version.

```python
from claude_agent_sdk import tool, create_sdk_mcp_server

@tool("add", "Add two numbers", {"a": float, "b": float})
async def add(args):
    total = args["a"] + args["b"]
    return {"content": [{"type": "text", "text": str(total)}]}

server = create_sdk_mcp_server(name="math", version="1.0.0", tools=[add])
```

## 33: What are subagents?

A subagent is a smaller agent that the main agent can start for a focused job. It has its own prompt, its own tool list and its own context window. The main agent gets back only the final result, which keeps its context small. You define subagents in the `agents` option.

## 34: How do you define a subagent?

Add an entry to the `agents` option with a `description`, a `prompt` and a `tools` list. The description helps the main agent decide when to delegate. The subagent tool must also be allowed in the parent run.

```typescript
options: {
  allowedTools: ["Read", "Grep", "Agent"],
  agents: {
    "code-reviewer": {
      description: "Reviews code changes for bugs and security issues",
      prompt: "You review code. Report problems with file and line numbers.",
      tools: ["Read", "Grep", "Glob"],
    },
  },
}
```

## 35: Why use a subagent instead of one long prompt?

A subagent keeps noise out of the main context. A review or a search can read many files, but the main agent only sees the summary. Subagents also let you limit tools per job, so a reviewer cannot edit files even if the main agent can.

## 36: What is a session in the Agent SDK?

A session is one saved conversation, with its messages and tool history. The SDK writes it to disk, and you can continue it later. Each session has an ID you get from the `init` message. Sessions let an agent pick up after a pause, a crash or a server restart.

## 37: How do you resume a session?

Pass the saved session ID in the `resume` option. The agent loads the earlier messages and continues with your new prompt. To continue the most recent session in the current directory without the ID, use `continue: true`.

```typescript
query({
  prompt: "Now add tests for that function",
  options: { resume: savedSessionId },
});
```

## 38: What is the difference between resume and continue?

`resume` takes an exact session ID, so you choose which conversation to load. `continue` loads the most recent session for the working directory. Use `resume` in servers with many users and `continue` for a single-user script.

## 39: What is streaming input mode?

Streaming input mode lets you send more user messages into a running session, instead of sending one fixed string. You pass an async iterable of user messages as the `prompt`. It is needed for interrupts, changing the permission mode mid-run and chat-style apps.

## 40: What is the Query object?

The object returned by `query()` is both an async iterable of messages and a control handle. It has methods such as `interrupt()`, `setPermissionMode(mode)` and `setModel(model)`. The control methods work only in streaming input mode.

## 41: How do you stop a run that is in progress?

In streaming input mode, call `interrupt()` on the query object. The current turn stops and the run ends. Without streaming input mode, you can end the run by closing the iterator, or by using an `AbortController` if the version you use exposes one.

## 42: How do you read usage and cost?

The result message includes cost and token usage. In TypeScript the cost field is `total_cost_usd`, and usage details are in `usage`. Add these values to your own logs per user or per job. The cost is calculated by the SDK, so compare it with your billing dashboard before you rely on it for invoices.

## 43: Does the SDK use the same tools as Claude Code?

Yes. The SDK runs the same agent engine that Claude Code uses, so the built-in tools, permission rules, hooks and settings format match. What you build with the SDK is the code around it: which prompts, which tools, which users and where the output goes.

## 44: What is the difference between the Agent SDK and the Claude Code CLI?

The CLI is a finished terminal app for people. The SDK is a library you call from your own code. The two share the engine, settings files, `CLAUDE.md` and skills. Teams often prototype in the CLI, then move the same setup into an SDK script for automation.

## 45: Can the SDK use MCP servers?

Yes. The `mcpServers` option takes servers that run as separate processes over stdio, as remote servers over HTTP or SSE, or as in-process servers from `createSdkMcpServer()`. The agent sees their tools with names in the `mcp__<server>__<tool>` format.

## 46: What are skills in the Agent SDK?

A skill is a folder with a `SKILL.md` file that holds instructions and optional scripts. The agent loads a skill when its description matches the task. Skills are discovered from the settings sources you enable, so include `"project"` if your skills live in the repo's `.claude/skills` folder.

## 47: What is the difference between a skill and a subagent?

A skill adds instructions and resources to the current agent's context. A subagent is a separate agent with its own context and tools. Use a skill for a how-to procedure, and a subagent for a job that needs isolation or different tools.

## 48: Can you change the model for one subagent?

Yes. Each subagent definition can set its own model, using a model alias such as `"sonnet"` or `"haiku"`, or a full model ID. Cheap models work well for search and classification subagents, and a bigger model can handle the main reasoning.

## 49: What is the main reason to use the Agent SDK instead of calling the API directly?

The SDK saves you from writing the agent loop, tool dispatch, permission checks, session storage and context management yourself. You get tested behavior for file edits, shell commands and searches. The trade-off is less control over each step, which you can win back with hooks and `canUseTool`.

## 50: What should you check before you run an agent in production?

Set a model explicitly, cap `maxTurns` and `maxBudgetUsd`, choose the permission mode and tool lists on purpose, and decide which settings sources to load. Handle every result subtype, log session IDs and costs, and run the agent inside a sandbox or container with only the files it needs.

# Moderate Questions (51-100)

## 51: How do you stream partial text as Claude writes it?

Set `includePartialMessages: true` in the options. The stream then includes partial assistant events with text deltas as they arrive. Render those deltas in the UI, and still wait for the final `assistant` message if you need the complete content block.

```typescript
for await (const message of query({
  prompt: "Explain closures in two paragraphs",
  options: { includePartialMessages: true },
})) {
  if (message.type === "stream_event") {
    // handle partial text deltas here
  }
}
```

## 52: How do you pass images or files in a prompt?

Use streaming input mode and send a user message whose content is an array of blocks. Each block can be text or an image with base64 data. Plain string prompts only carry text, so use the structured form for multimodal input.

## 53: How do you let a human approve tool calls with canUseTool?

Pass a `canUseTool` callback in the options. The SDK calls it when a tool needs a decision that the rules did not settle. Return `{ behavior: "allow" }` to run the tool, or `{ behavior: "deny", message: "..." }` to block it. Show the tool name and input in your UI so the person can decide.

```typescript
options: {
  canUseTool: async (toolName, input) => {
    const ok = await askUser(`Allow ${toolName}?`, input);
    return ok
      ? { behavior: "allow", updatedInput: input }
      : { behavior: "deny", message: "User rejected the call" };
  },
}
```

## 54: What is the difference between canUseTool and a PreToolUse hook?

A `PreToolUse` hook runs for every matching tool call, and you decide what happens in code. `canUseTool` runs only when the permission flow would otherwise ask, so it is the place for a human decision. Use hooks for fixed policy, and `canUseTool` for interactive approval.

## 55: What is the evaluation order for tool permissions?

Hooks run first and can allow, deny or pass. Deny rules come next, then the permission mode, then allow rules. If nothing settles the request, `canUseTool` is called. A deny from an earlier step cannot be overridden by a later allow, so put your strictest controls in deny rules and hooks.

## 56: How do permission rules work in settings files?

Rules are strings such as `Bash(npm test)` or `Read(./secrets/**)`. They go in the `allow`, `ask` and `deny` lists of a settings file, or in the SDK options. A rule can match a tool and a pattern for its input. Use specific rules, because a broad `Bash` allow lets the agent run any command.

## 57: How do you change the permission mode during a run?

In streaming input mode, call `query.setPermissionMode("acceptEdits")` or another valid mode. The new mode applies to the next tool decisions. This lets a run start in `plan` mode, let the person approve a plan, then move to an edit mode.

## 58: How do you change the model during a run?

In streaming input mode, call `query.setModel("claude-haiku-5-5")` to switch model. Pass `undefined` or `"default"` to go back to the default. This is useful to use a cheap model for simple turns and a larger model for hard ones.

## 59: What is the difference between disallowedTools and deny rules in a permission mode?

Both block a tool, but `disallowedTools` is a fixed list in the options, so the tool is removed for the run. A deny rule can carry a pattern, such as blocking `Bash(rm *)` while leaving other Bash commands allowed. Use the list for whole tools and rules for patterns.

## 60: How do you add an MCP server that runs as a separate process?

Add it to `mcpServers` with a `command` and `args` for stdio transport. For a remote server, use a `type` of `"http"` or `"sse"` with a `url`. Each server's tools become available as `mcp__<server>__<tool>`, so you still need to allow them.

```typescript
options: {
  mcpServers: {
    github: {
      type: "stdio",
      command: "npx",
      args: ["-y", "@modelcontextprotocol/server-github"],
      env: { GITHUB_TOKEN: process.env.GITHUB_TOKEN },
    },
  },
  allowedTools: ["mcp__github__search_repositories"],
}
```

## 61: Why should you prefer a CLI over an MCP server when one exists?

A CLI such as `gh` or `aws` is already known to the model, works with the same auth the user has, and adds no extra server process. An MCP server adds tool schemas to every request, which costs tokens. Use an MCP server when the tool has no good CLI or needs a shared, structured API.

## 62: How do you control what a custom MCP tool returns?

Your handler returns a `content` array. Text blocks are the usual choice. Keep results short, and return structured data as JSON text when the model needs to reason about it. Large raw output fills the context and slows later turns, so trim it in the handler.

## 63: How do you report a tool error back to Claude?

Return a result with `isError: true` and a text message that explains what went wrong. The model sees the error and can retry with different input. Throwing inside a handler also works in many setups, but returning an explicit error is clearer and easier to test.

## 64: How do you pass secrets to tools without putting them in prompts?

Keep secrets in environment variables or in the process that runs your custom tool. The handler reads them from `process.env` when it runs. Never put them in the `prompt` or the `systemPrompt`, because those are stored in the session transcript.

## 65: What is the cost of a long session?

Each turn sends the whole conversation again, so input tokens grow with the session. Prompt caching helps with the repeated prefix. Long sessions also make resumed runs slower and more expensive, so start a new session when the old context is no longer needed.

## 66: How do you keep context small in a long agent run?

Use subagents for searches and reads, so their large outputs stay out of the main context. Trim tool output in custom tools, use `Grep` before `Read`, and keep `CLAUDE.md` and skills short. Context compaction also happens automatically, but do not depend on it to keep costs down.

## 67: What is context compaction?

When a conversation gets close to the context limit, the SDK can summarize older messages and continue with the summary. It keeps long runs going, but details from early turns can be lost, so put key rules in `systemPrompt` or `CLAUDE.md`.

## 68: What do the PostToolUse hooks let you do?

A `PostToolUse` hook runs after a tool returns. You can log the call, count tool usage, redact secrets from output or add context for the next turn. It does not undo the tool, so use `PreToolUse` when you need to stop a call before it runs.

## 69: How do you log every tool call for an audit trail?

Add `PreToolUse` and `PostToolUse` hooks with an empty `matcher` (or no matcher) so they match all tools. Write the session ID, tool name, input and timestamp to your audit store. Redact secrets before writing, since tool inputs can contain tokens.

## 70: How do you run the same agent with different tool sets per user?

Build the options object per request. Pass a different `allowedTools`, `disallowedTools` and `mcpServers` for each user role. Do not rely on the prompt to hide tools, because the model can be tricked. Only the options control which tools exist.

## 71: How do you limit what files an agent can touch?

Set `cwd` to the project folder and use deny rules such as `Read(./.env)` or `Edit(./secrets/**)`. Run the agent in a container with only that folder mounted. A path rule is useful, but the filesystem boundary is the real guarantee.

## 72: What is a hook matcher?

A matcher is the string that decides which tool calls a hook runs for. It is a tool name such as `"Edit"` or `"Bash"`, or a pipe-separated list such as `"Edit|Write"`. Leaving it out makes the hook run for every tool. Matchers keep hook code simple and fast.

## 73: What should a hook return to allow a tool call?

Return an empty object or `{}` to let the default flow continue. Return a `permissionDecision` of `"allow"` to approve the call in the hook, or `"deny"` to block it. Returning allow does not skip deny rules set in the settings, because the stricter rule still applies.

## 74: How do you change tool input in a hook?

A `PreToolUse` hook can return an `updatedInput` value in its `hookSpecificOutput`. The SDK then runs the tool with the new input. Use this carefully, for example to add a `--dry-run` flag or to scope a path, and log the change.

## 75: How do you handle a subagent's result in the main agent?

The main agent receives the subagent's final message as a tool result. It can use that summary in its next step. If you need the raw subagent steps, read the session transcript, since the parent stream shows only the delegation and the result.

## 76: How do you stop a subagent from running forever?

Give the subagent a narrow prompt and a short tool list. The main run's `maxTurns` limit also caps the parent, but a subagent has its own loop, so write its prompt to stop after a clear finish point. Watch the `SubagentStop` hook to log when each one ends.

## 77: How do you pick a model for each subagent?

Match the model to the job. Use `claude-haiku-5-5` for quick search, file listing and classification. Use `claude-sonnet-5-5` for most coding work. Use `claude-opus-5-5` for hard design or security reasoning. Measure quality and cost on a small set of real tasks before you commit.

## 78: How do you run multiple agents at the same time?

Start several `query()` calls with `Promise.all` or separate async tasks. Each call has its own session, so their state does not mix. Limit the number of parallel runs to avoid rate limits, and give each run its own `cwd` or git worktree if they write files.

```typescript
const jobs = repos.map((repo) =>
  collectResult(
    query({
      prompt: "Find TODO comments",
      options: { cwd: repo, maxTurns: 10 },
    }),
  ),
);
const results = await Promise.all(jobs);
```

## 79: Why should parallel agents use separate working copies?

Two agents writing the same file will overwrite each other or produce conflicting edits. Give each agent its own git worktree or copy of the repo, then merge the results in a separate step. Read-only agents can share a folder safely.

## 80: How does the SDK handle rate limits and API errors?

The SDK surfaces API errors in the stream, and the result message reports an error subtype when the run cannot finish. Retry with exponential backoff in your own code for transient failures. Do not retry blindly when the cause is a bad request or a budget limit, because the same error repeats.

## 81: How do you test an agent?

Test the parts you own: custom tools, hooks, permission callbacks and your parsing of the result message. For the agent run, use a fixed prompt, a small fixture repo and checks on the files it changes or the answer it returns. Keep the test cheap by using `claude-haiku-5-5` and a low `maxTurns`.

## 82: How do you mock a custom tool in tests?

Keep the handler as a plain function you can import. Test it directly with normal unit tests. For the agent loop, use a test fixture that calls the handler with known input and checks the output. Do not hit real external services from a unit test.

## 83: How do you debug why the agent did something?

Log every message in the stream, including the `init` message, tool calls, tool results and the result message. Save the session ID so you can resume or read the transcript. Hooks are useful for adding log lines at the exact tool call that surprised you.

## 84: What does setting thinking do?

The `thinking` option controls extended reasoning for models that support it. A value of `{ type: "adaptive" }` lets the model decide how much to think on each turn. Use it when a task needs more careful reasoning, and check the cost, since thinking tokens are billed as output tokens.

## 85: How do you set environment variables for the agent's commands?

Pass an `env` object in the options. The SDK uses it for the agent process and the commands it runs. Pass only the variables the agent needs, rather than all of `process.env`, so secrets do not leak into command output.

## 86: How do you get the list of skills or slash commands the agent has?

Use the Query object's `supportedCommands()` method in streaming input mode. It returns what the session can run. This helps a UI show available commands to the user before they type anything.

## 87: What is forkSession used for?

`forkSession()` copies a saved session into a new session ID. The copy has the same history, so you can try a different direction without changing the original. Use it when a user wants to branch a conversation or test two prompts on the same starting point.

## 88: How do you list and read past sessions?

Use the exported helpers `listSessions()` and `getSessionMessages()`, which read the sessions stored on disk. They let you build a history page or an audit view. You can also use `renameSession()` and `tagSession()` to label them.

## 89: How do you use the SDK in a web server?

Create one `query()` per user request or per chat turn, store the session ID in your database, and stream the messages to the client over server-sent events or WebSockets. Keep the agent process in a container, and never run it with `bypassPermissions` on user input you do not trust.

## 90: How do you handle a long-running task that takes minutes?

Use a background job queue. Start the agent in a worker, store the session ID and status, and let the client poll or subscribe for updates. Set `maxTurns` and `maxBudgetUsd` so a stuck job stops by itself.

## 91: Can you use the Agent SDK inside a GitHub Action?

Yes. Install the package in a workflow step, pass the API key from repository secrets, and run a script that calls `query()`. Give the job only the permissions it needs, and comment on the pull request with the result. This pattern works well for review bots and issue triage.

## 92: How should you handle secrets in a GitHub Action?

Store the API key in encrypted secrets and read it through `process.env.ANTHROPIC_API_KEY`. Do not echo it in logs. Restrict the workflow token permissions to what the agent needs, since a prompt injection in an issue could try to misuse them.

## 93: What is the difference between the TypeScript and Python packages?

Both wrap the same engine and share the same concepts: `query()`, options, tools, hooks, subagents and sessions. The names differ in style, such as `maxTurns` in TypeScript and `max_turns` in Python. Check the reference for each language, because a few options or helpers exist in only one of them.

## 94: How do you use Python hooks?

Pass a `hooks` dict to `ClaudeAgentOptions`, with keys such as `"PreToolUse"` and values that hold a `HookMatcher` with a matcher and a list of async callback functions. The callback receives the input and a context object, and returns a dict with the decision.

## 95: What is the Bedrock or Vertex setup for the SDK?

Set the provider's environment variable, such as `CLAUDE_CODE_USE_BEDROCK=1` or `CLAUDE_CODE_USE_VERTEX=1`, and configure the cloud credentials as usual. Pick model IDs that exist on that platform, since IDs differ between the Anthropic API and the cloud provider.

## 96: How do you choose between the Anthropic API and a cloud provider?

Use the Anthropic API for the newest models and features first. Use Bedrock or Vertex when your company needs its data to stay in its cloud account, or when billing and access control already run there. Feature availability can lag between platforms, so test the agent on the platform you will deploy to.

## 97: How do you keep a session from growing too large?

Start a fresh session for each new task, and summarize the important results into a short note that you pass as the next prompt. Resume only when the earlier context is still needed. This keeps cost and latency predictable.

## 98: How do you use a custom system prompt for a specific project?

Put the project rules in `CLAUDE.md` at the project root and include the `"project"` setting source. Add task-specific rules to `systemPrompt` in the code. Keep the two short, because both are sent with every turn.

## 99: How do you stop an agent from editing files outside a folder?

Set `cwd` to the folder, use deny rules for paths outside it, and avoid giving tools that take arbitrary paths without a check. A `PreToolUse` hook can verify the file path against an allowed list and deny anything outside it, which gives a clear message to the model.

## 100: What should you log for each agent run?

Log the session ID, user or job ID, model, options that matter (permission mode, tool lists, settings sources), the number of turns, the cost and usage from the result, the result subtype, and every tool call with its outcome. These records help with debugging, cost reports and audits.

# Advanced Questions (101-150)

## 101: How does the Agent SDK's agent loop differ from a hand-written tool-use loop?

A hand-written loop calls `messages.create`, checks for `tool_use` blocks, runs each tool, appends `tool_result` blocks and calls again. The SDK does the same cycle, but it also manages permissions, hook dispatch, streaming, session persistence and context compaction. The engine is the same one Claude Code runs, so behavior like tool ordering and error handling is tested in one place.

## 102: How does a run decide to stop?

The loop ends when the model returns a response with no tool calls, when `maxTurns` is reached, when the budget cap is reached, when an error stops execution, or when the query is interrupted. The result message carries the subtype that explains which one happened, so check it rather than assuming success.

## 103: How does the SDK handle parallel tool calls in one turn?

When the model asks for several independent tools in one response, the engine can run them together, and their results return in the next request. Tools that write to the same file should not run at the same time, so design write tools to be idempotent or to take a lock. Read-only tools are the safe ones to parallelize.

## 104: What happens to permission decisions when a session is resumed?

A resumed run does not restore the permission setup from the old run. Your code passes the options again, so the permission mode, allow lists and hooks must be sent on every call. Do not assume that a session approved earlier stays approved after a restart.

## 105: How would you design a safe multi-tenant agent service?

Run each tenant's agent in its own container or microVM with its own filesystem and network policy. Build options per request from the tenant's role, use deny rules and a `PreToolUse` hook to enforce paths and commands, keep API keys out of the sandbox, and log every session. The model is not a security boundary, so the isolation must come from the runtime.

## 106: How do you use the sandbox settings in Claude Code with the SDK?

Claude Code supports sandboxed command execution that restricts filesystem and network access for Bash. When you run the SDK, configure the sandbox through the settings the SDK loads, and verify the behavior in your environment with a test that tries to read a forbidden path. Do not assume a setting is active without checking it.

## 107: Why is prompt injection a serious risk for SDK agents?

Tool results, web pages and files can contain text that tells the model to run a command or send data out. If the agent has write or shell access, that text can cause real harm. Limit the tools to the job, avoid `bypassPermissions` for untrusted input, keep secrets out of the context, and add a hook that blocks network calls to unknown hosts.

## 108: How do you protect credentials from an agent that can run Bash?

Do not store long-lived secrets in the sandbox environment. Use short-lived tokens with narrow scopes, and inject them through a proxy or a tool that performs the call on the agent's behalf. Add `Bash` deny rules for commands that print environment variables, and scan tool output for secret patterns in a `PostToolUse` hook.

## 109: How does the SDK interact with prompt caching?

Each request resends the system prompt, tool definitions and earlier messages. The stable prefix can be cached, so keeping the system prompt, tool list and `CLAUDE.md` content stable between turns lowers cost. Changing a tool list or a system prompt mid-session invalidates the cached prefix, so do that rarely.

## 110: What does changing the tool list mid-session cost?

Tool definitions are part of the cached prefix, so changing them breaks the cache for later turns. The cost shows up as higher input tokens on those turns. If you need different tools for different steps, consider a subagent with its own list instead of changing the main agent's list.

## 111: How do you measure the cost per task accurately?

Sum the cost and usage from each result message, including subagent runs when they are reported. Compare the numbers with your billing data, since caching, batch discounts and cloud pricing can differ. Record the model, turn count and cache hit rate per task to find the expensive patterns.

## 112: What affects the latency of a run?

Latency comes from the number of turns, the model size, the size of the context, the tool execution time (especially shell commands and web fetches) and the network round trips to the API. Subagents add time when they run in sequence. Reducing turns with clearer prompts usually gives the biggest gain.

## 113: How do you design tools that work well for an agent?

Give each tool one clear job and a name that says what it does. Write a precise description with the input format and an example. Return compact, structured output, and errors that say what to try next. Avoid tools that take free-form code strings when a narrower action would do, since narrow tools are safer and easier for the model to use.

## 114: How do you version custom tools that other teams depend on?

Put the tool definitions in a shared package with a semantic version. Keep the name and input schema stable, and add optional fields rather than renaming them. Because the tool name includes the server name, changing the server name breaks every `allowedTools` entry and hook matcher, so treat it as a breaking change.

## 115: How do you test hook behavior?

Export the hook functions so you can call them with fake inputs in unit tests. Check the returned decision for allowed and denied cases, including paths with `..` and commands with extra spaces. Then run one integration test with a real session to confirm the SDK calls the hook at the right moment.

## 116: What is the risk of matchers that are too broad?

A broad matcher runs the hook for every tool, which slows each call and can block tools you did not intend to block. A narrow matcher can miss a tool, which leaves a gap. Test each hook against the full list of tool names it should cover, including MCP tools named `mcp__<server>__<tool>`.

## 117: How do you handle a hook that throws an error?

Catch errors inside the hook and decide on a fail-open or fail-closed policy on purpose. For a security check, fail closed by returning a deny decision with a reason. For logging, fail open so the run continues. Never let an unexpected exception quietly approve a risky tool.

## 118: How do you coordinate a main agent and several subagents on one task?

Have the main agent plan the work, then give each subagent a narrow brief, the files to read and the output format to return. Ask for summaries with file paths and line numbers, so the main agent can verify them. Keep subagent tool lists minimal, and merge their findings in one final step.

## 119: How does the SDK relate to the Model Context Protocol?

The SDK uses MCP for external tools. Servers run as stdio processes, HTTP or SSE endpoints, or in-process servers created by `createSdkMcpServer()`. Tools from any MCP server appear to the agent the same way, so you can mix your own functions with third-party servers in one run.

## 120: How do you expose a resource (not a tool) to the agent?

MCP servers can expose resources such as files or records. The SDK's agent reads tools, so the usual pattern is to wrap the resource in a read-only tool with a clear description, such as `get_ticket(id)`. Keep the tool narrow so the agent cannot read more data than it should.

## 121: What is the trade-off between one large agent and many small ones?

One agent keeps full context and makes coordination simple, but its context grows and it can take more wrong turns. Many small agents keep context focused and can run in parallel, but they need careful handoffs and can repeat work. Start with one agent, and split only when a clear sub-task benefits from isolation.

## 122: How do you make an agent deterministic enough for production?

You cannot fully control the model's output, so reduce the variation. Use a fixed model version, low temperature when the API exposes it, clear output formats, validation of tool inputs with schemas, and checks on the final result. Where the output is structured, validate it in code and retry with the error message.

## 123: How do you enforce a JSON output shape?

Ask for the format in `systemPrompt` or the prompt, then validate the final text in your code with a schema library such as Zod. If it fails, send the error back in a new query that resumes the session. Keep the schema in code so the checks and the prompt do not drift apart.

## 124: How do you handle a session that was created by an older SDK version?

Check the SDK changelog for breaking changes before you upgrade in production. Test resume on a copy of real sessions before you roll out the new version. If the transcript format changes, a resume can fail, so keep a fallback that starts a new session with a summary.

## 125: How do you upgrade the Agent SDK safely?

Pin the exact version in `package.json`, read the changelog, and run your test suite plus a set of golden agent runs with saved expected checks. Watch the permission and hook behavior closely, since small changes there can change what the agent is allowed to do. Roll out to a small share of traffic first.

## 126: How would you build a code review agent for pull requests?

Run the agent in a CI job with read access to the diff and the repo. Give it `Read`, `Grep` and `Glob`, and a `code-reviewer` subagent with the same read-only tools. Ask for findings with file and line references in a fixed format, then post them as review comments. Set `maxTurns` and `maxBudgetUsd`, and never give it write tools on the default branch.

## 127: How would you design an incident triage agent?

Give it read-only access to logs and metrics through custom tools that call your observability API with scoped tokens. Have it produce a summary with hypotheses and the evidence for each. Do not let it restart services or change config by default. Add a `canUseTool` prompt for any action that writes, so a person approves it.

## 128: How would you build a long-running refactoring agent?

Work in a separate git branch or worktree, split the refactor into small tasks, and run one session per task with a short prompt and the relevant files. Run the test suite after each task through a hook or a Bash step, and stop on failures. Keep a progress file in the repo so a resumed session knows what is done.

## 129: How do you keep the agent from making repeated mistakes across sessions?

Put durable rules in `CLAUDE.md` or in skills, not in one session's history. The SDK loads these through the settings sources, so every new session starts with them. Update the files when you see a repeated mistake, and review those changes like code.

## 130: What is a skill's role in a production agent?

Skills hold procedures, such as how to run migrations or how to write a release note, along with any scripts they need. The agent loads a skill only when the task matches its description, so skills keep the base context small. Keep each skill's description precise, since a vague description either triggers too often or never triggers.

## 131: How do you ship scripts with a skill safely?

Keep scripts small and reviewed, make them read only where possible, and avoid scripts that download and run code. Because the agent may run them through Bash, the permission rules still apply. Test the script in a sandbox before shipping the skill.

## 132: How do you handle a session that needs human input mid-task?

Use `canUseTool` to pause for a decision, or end the run with a clear question in the result and resume later with a new prompt. For a long wait, store the session ID and the pending question, then resume when the person replies. This avoids holding a process open for hours.

## 133: How do you use the Agent SDK with a message queue?

Each job message holds the prompt, the user ID and the session ID if one exists. A worker reads the message, builds options for that user, runs `query()`, writes results and the new session ID, then acknowledges the message. Make the worker idempotent, because a retry can run the same job twice.

## 134: How do you handle a crash in the middle of a run?

Save the session ID early, before the run finishes, and write each message you receive to durable storage. On restart, read the last saved state and resume the session, or start a new one with a summary if the transcript is unusable. Make tool actions idempotent where possible, since a retry can repeat a side effect.

## 135: What is the risk of a hook that sends data to an external service?

A hook sees tool inputs and outputs, which can include source code, customer data or secrets. Sending them to an outside service adds a data leak path and a new point of failure. Redact fields first, send only what the service needs, and log its failures without blocking the agent unless the check is a security gate.

## 136: How do you rate-limit tool calls?

Count calls in a `PreToolUse` hook using a per-session counter or a shared store such as Redis. Deny the call with a clear message when the limit is reached. This stops runaway loops that burn budget without hitting `maxTurns`, for example repeated web fetches.

## 137: How do you use the Agent SDK with a database safely?

Expose database work through narrow custom tools, such as `get_order_by_id`, that run parameterized queries with a read-only role. Avoid a tool that takes raw SQL. If a write tool is needed, add validation, a hook that requires approval, and an audit log. Test the role's permissions directly, not through the agent.

## 138: What is the trade-off of in-process MCP servers compared with stdio servers?

In-process servers from `createSdkMcpServer()` are fast to start and easy to share state with, since they run in your app. A stdio server runs as a separate process, which isolates crashes and memory use but adds startup time and IPC overhead. Use in-process servers for your own logic, and stdio for code you want isolated or written in another language.

## 139: How do you handle tools that are slow?

Set a clear timeout inside the handler and return an error or partial result when it expires. Tell the model in the tool description how long it may take. For jobs that take minutes, start the work in a background job and have a second tool check its status.

## 140: How do you design a hook order for a complex policy?

Put cheap, strict checks first, such as path and command rules, so denied calls stop early. Put logging last, so it records the final decision. Keep each hook focused on one concern, and document the order, since hooks for the same event run in the order they are listed.

## 141: What is the difference between setting permissions in the settings files and in SDK options?

Settings files are shared by the team and by the CLI, so they hold policy that applies everywhere. SDK options are set per run by your code, so they can differ by user or job. Use settings for the baseline rules and options for per-request limits, and keep both in version control so the rules can be reviewed.

## 142: How do you verify that a sandbox is working?

Write tests that try to read a secret file, write outside the project, reach a blocked host and run a forbidden command. Each should fail as intended. Run these tests in the same image and runtime you deploy, because a local laptop may have different defaults.

## 143: How do you pick between the Agent SDK and a workflow engine?

Use a workflow engine when the steps are known in advance and each step is a fixed call. Use the Agent SDK when the path depends on what the model finds, such as debugging or open-ended research. Many systems combine both: a workflow runs the steps, and an agent handles the step that needs judgment.

## 144: How do you evaluate agent quality over time?

Keep a set of tasks with expected results, such as a failing test that must pass or a file that must be created. Run the set on each model or SDK upgrade, and score the outcomes with code checks, plus a rubric for the harder cases. Track cost and turns alongside the pass rate, since a cheaper change can still hurt quality.

## 145: How do you use the Agent SDK for a data pipeline?

Use the agent to write or repair pipeline code, and run the pipeline itself with normal tooling. Give the agent a sandbox with sample data, not production data, and review its changes through a pull request. Keep the scheduled run deterministic, and use the agent only for the parts that change often.

## 146: What are the main security risks of giving an agent shell access?

The agent can read secrets from the environment, send data over the network, delete files, install packages from untrusted sources and run commands it reads in a web page. Limit the shell with deny rules, run in a container without secrets, restrict network egress, and log every command. Treat shell access as a privilege to grant narrowly.

## 147: How do you design for cost control across many users?

Set a per-run `maxBudgetUsd` and `maxTurns` based on the task type, track spend per user and per day, and stop new runs when a team's budget is spent. Use cheaper models for simple tasks, and keep sessions short. Show users their usage so they can plan their work.

## 148: How do you handle a model upgrade in an agent service?

Test the new model on your evaluation set before switching, and compare pass rate, turns, latency and cost. Roll out to a small share of traffic, watch the result subtypes and your audit logs, and keep the old model ID ready to switch back. Pin model IDs in config rather than relying on the default.

## 149: What does a good answer to "how would you host an agent?" include?

Cover the runtime (a container or microVM per run), the filesystem and network policy, how secrets are injected, how sessions are stored and resumed, how jobs are queued and retried, how costs and turns are capped, and how logs and audit trails are kept. Mention how you test the sandbox and how the agent is upgraded.

## 150: What is the most important thing to remember about the Agent SDK in production?

The model decides what to do, but your code decides what it is allowed to do. Set tools, permissions, budgets and isolation in code and in the runtime, not in the prompt. Then the agent can be useful while a mistake or a prompt injection stays contained.
