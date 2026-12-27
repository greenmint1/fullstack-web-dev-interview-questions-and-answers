# Cline and Roo Code Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Cline and Roo Code, the two AI coding agents that run inside VS Code. The questions are split into 50 easy, 50 moderate and 50 advanced. The answers target the VS Code extensions as they stood in late 2026, with the Cline 3.x and 4.x releases and the Roo Code 3.x line. Feature names and settings can change between releases, so check the official docs before you rely on a detail.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Cline?](#1-what-is-cline)
- [2: What is Roo Code and how is it related to Cline?](#2-what-is-roo-code-and-how-is-it-related-to-cline)
- [3: How do you install Cline and Roo Code?](#3-how-do-you-install-cline-and-roo-code)
- [4: What does Cline's Plan mode do?](#4-what-does-clines-plan-mode-do)
- [5: What does Cline's Act mode do?](#5-what-does-clines-act-mode-do)
- [6: What are the built-in modes in Roo Code?](#6-what-are-the-built-in-modes-in-roo-code)
- [7: How does Roo Code's Code mode differ from Ask mode?](#7-how-does-roo-codes-code-mode-differ-from-ask-mode)
- [8: What is the Architect mode in Roo Code?](#8-what-is-the-architect-mode-in-roo-code)
- [9: What is the Debug mode in Roo Code?](#9-what-is-the-debug-mode-in-roo-code)
- [10: What does bring your own API key mean for these extensions?](#10-what-does-bring-your-own-api-key-mean-for-these-extensions)
- [11: Which model providers can you connect to?](#11-which-model-providers-can-you-connect-to)
- [12: What is a checkpoint in Cline?](#12-what-is-a-checkpoint-in-cline)
- [13: How do you restore a checkpoint in Cline?](#13-how-do-you-restore-a-checkpoint-in-cline)
- [14: What can you reference with the @ mention in Cline?](#14-what-can-you-reference-with-the--mention-in-cline)
- [15: What is auto-approve?](#15-what-is-auto-approve)
- [16: What is YOLO mode in Cline?](#16-what-is-yolo-mode-in-cline)
- [17: What is the clinerules file used for?](#17-what-is-the-clinerules-file-used-for)
- [18: Where do custom instructions go in Cline?](#18-where-do-custom-instructions-go-in-cline)
- [19: What is an MCP server in the context of Cline?](#19-what-is-an-mcp-server-in-the-context-of-cline)
- [20: How does Cline ask for approval before it edits a file?](#20-how-does-cline-ask-for-approval-before-it-edits-a-file)
- [21: What is the rules folder in Roo Code?](#21-what-is-the-rules-folder-in-roo-code)
- [22: What does the rooignore file do?](#22-what-does-the-rooignore-file-do)
- [23: What does the clineignore file do?](#23-what-does-the-clineignore-file-do)
- [24: What is a task in Cline or Roo Code?](#24-what-is-a-task-in-cline-or-roo-code)
- [25: What is the context window and why does it matter for these agents?](#25-what-is-the-context-window-and-why-does-it-matter-for-these-agents)
- [26: What does Cline's file read tool do?](#26-what-does-clines-file-read-tool-do)
- [27: What does Cline's edit tool do?](#27-what-does-clines-edit-tool-do)
- [28: What does Cline's command tool do?](#28-what-does-clines-command-tool-do)
- [29: What does it mean that Cline can use a browser?](#29-what-does-it-mean-that-cline-can-use-a-browser)
- [30: What is the Plan and Act toggle used for?](#30-what-is-the-plan-and-act-toggle-used-for)
- [31: What does Roo Code's Ask mode return?](#31-what-does-roo-codes-ask-mode-return)
- [32: What is an API configuration profile in Roo Code?](#32-what-is-an-api-configuration-profile-in-roo-code)
- [33: Why would you pick a cheaper model for one mode and a stronger one for another?](#33-why-would-you-pick-a-cheaper-model-for-one-mode-and-a-stronger-one-for-another)
- [34: What does the task history show?](#34-what-does-the-task-history-show)
- [35: What are the main tokens and cost figures shown in the extension?](#35-what-are-the-main-tokens-and-cost-figures-shown-in-the-extension)
- [36: What is prompt caching and why do these agents use it?](#36-what-is-prompt-caching-and-why-do-these-agents-use-it)
- [37: What is a diff view?](#37-what-is-a-diff-view)
- [38: What does it mean to reject a change?](#38-what-does-it-mean-to-reject-a-change)
- [39: Can Cline work with a git repository?](#39-can-cline-work-with-a-git-repository)
- [40: Should you commit your own work before you start a big task?](#40-should-you-commit-your-own-work-before-you-start-a-big-task)
- [41: What is the Problems panel and how do the agents use it?](#41-what-is-the-problems-panel-and-how-do-the-agents-use-it)
- [42: What does a new chat do in Cline?](#42-what-does-a-new-chat-do-in-cline)
- [43: What is the purpose of the slash commands in Cline?](#43-what-is-the-purpose-of-the-slash-commands-in-cline)
- [44: What is context compaction?](#44-what-is-context-compaction)
- [45: What is the first thing you should check after installing a new agent?](#45-what-is-the-first-thing-you-should-check-after-installing-a-new-agent)
- [46: Why do these agents ask for permission to run commands?](#46-why-do-these-agents-ask-for-permission-to-run-commands)
- [47: What does a timeout or failed command look like in the chat?](#47-what-does-a-timeout-or-failed-command-look-like-in-the-chat)
- [48: Can you stop an agent in the middle of a task?](#48-can-you-stop-an-agent-in-the-middle-of-a-task)
- [49: What is the difference between a file change and a checkpoint?](#49-what-is-the-difference-between-a-file-change-and-a-checkpoint)
- [50: What is a good first task to try with Cline or Roo Code?](#50-what-is-a-good-first-task-to-try-with-cline-or-roo-code)

### Moderate Questions (51-100)

- [51: How do you write a good clinerules file?](#51-how-do-you-write-a-good-clinerules-file)
- [52: How do you scope a rule to one part of a project?](#52-how-do-you-scope-a-rule-to-one-part-of-a-project)
- [53: How do Roo Code rules differ between shared and mode-specific folders?](#53-how-do-roo-code-rules-differ-between-shared-and-mode-specific-folders)
- [54: How do you create a custom mode in Roo Code?](#54-how-do-you-create-a-custom-mode-in-roo-code)
- [55: Why would you limit the tools a custom mode can use?](#55-why-would-you-limit-the-tools-a-custom-mode-can-use)
- [56: What is the Orchestrator mode in Roo Code?](#56-what-is-the-orchestrator-mode-in-roo-code)
- [57: What were Boomerang tasks in Roo Code?](#57-what-were-boomerang-tasks-in-roo-code)
- [58: When should you use a subtask instead of one long chat?](#58-when-should-you-use-a-subtask-instead-of-one-long-chat)
- [59: How do you set up MCP servers in Cline?](#59-how-do-you-set-up-mcp-servers-in-cline)
- [60: What does a typical MCP server entry look like?](#60-what-does-a-typical-mcp-server-entry-look-like)
- [61: How do you keep secrets out of MCP server configs?](#61-how-do-you-keep-secrets-out-of-mcp-server-configs)
- [62: What does auto-approve for MCP tools do?](#62-what-does-auto-approve-for-mcp-tools-do)
- [63: What happens when an MCP server fails to start?](#63-what-happens-when-an-mcp-server-fails-to-start)
- [64: How do you use a local model with Cline or Roo Code?](#64-how-do-you-use-a-local-model-with-cline-or-roo-code)
- [65: Why does a weaker model often fail at agent tasks?](#65-why-does-a-weaker-model-often-fail-at-agent-tasks)
- [66: What is a context window limit error, and what do you do about it?](#66-what-is-a-context-window-limit-error-and-what-do-you-do-about-it)
- [67: How does @ mention for a folder help the agent?](#67-how-does--mention-for-a-folder-help-the-agent)
- [68: What is the codebase indexing feature in Roo Code?](#68-what-is-the-codebase-indexing-feature-in-roo-code)
- [69: What do you do if the agent keeps editing the same file in circles?](#69-what-do-you-do-if-the-agent-keeps-editing-the-same-file-in-circles)
- [70: How do you run a test as part of the agent's work?](#70-how-do-you-run-a-test-as-part-of-the-agents-work)
- [71: How do you let the agent use a browser to test a web app?](#71-how-do-you-let-the-agent-use-a-browser-to-test-a-web-app)
- [72: What is a good way to review a large set of agent changes?](#72-what-is-a-good-way-to-review-a-large-set-of-agent-changes)
- [73: How do you keep a long task from drifting?](#73-how-do-you-keep-a-long-task-from-drifting)
- [74: What is a Memory Bank in Cline?](#74-what-is-a-memory-bank-in-cline)
- [75: How do you set up a Memory Bank?](#75-how-do-you-set-up-a-memory-bank)
- [76: What is the difference between checkpoints and Memory Bank?](#76-what-is-the-difference-between-checkpoints-and-memory-bank)
- [77: How do you use the agent with an existing team workflow?](#77-how-do-you-use-the-agent-with-an-existing-team-workflow)
- [78: What is the best way to use the agent for a bug fix?](#78-what-is-the-best-way-to-use-the-agent-for-a-bug-fix)
- [79: How do you ask for a refactor safely?](#79-how-do-you-ask-for-a-refactor-safely)
- [80: Why should the agent write tests before it changes code?](#80-why-should-the-agent-write-tests-before-it-changes-code)
- [81: How do you handle secrets in a project that the agent can read?](#81-how-do-you-handle-secrets-in-a-project-that-the-agent-can-read)
- [82: What does the agent do with a terminal command that needs input?](#82-what-does-the-agent-do-with-a-terminal-command-that-needs-input)
- [83: How do you control which model runs a particular task?](#83-how-do-you-control-which-model-runs-a-particular-task)
- [84: How do you tell whether a task costs too much?](#84-how-do-you-tell-whether-a-task-costs-too-much)
- [85: What are the trade-offs of using auto-approve for reads but not for edits?](#85-what-are-the-trade-offs-of-using-auto-approve-for-reads-but-not-for-edits)
- [86: What is a safe way to try YOLO mode?](#86-what-is-a-safe-way-to-try-yolo-mode)
- [87: How does Cline handle a mistake it made earlier in the task?](#87-how-does-cline-handle-a-mistake-it-made-earlier-in-the-task)
- [88: How do you use the agent with a monorepo?](#88-how-do-you-use-the-agent-with-a-monorepo)
- [89: What is the best way to write the first prompt for a new feature?](#89-what-is-the-best-way-to-write-the-first-prompt-for-a-new-feature)
- [90: How do you check that the agent followed the project's style?](#90-how-do-you-check-that-the-agent-followed-the-projects-style)
- [91: What is a typical use of a custom Roo Code mode for documentation?](#91-what-is-a-typical-use-of-a-custom-roo-code-mode-for-documentation)
- [92: How do you give the agent access to an internal API?](#92-how-do-you-give-the-agent-access-to-an-internal-api)
- [93: What is a common reason an MCP tool call fails?](#93-what-is-a-common-reason-an-mcp-tool-call-fails)
- [94: How do you update the agent's rules when the team changes a standard?](#94-how-do-you-update-the-agents-rules-when-the-team-changes-a-standard)
- [95: How do you keep prompts from repeating the same instructions?](#95-how-do-you-keep-prompts-from-repeating-the-same-instructions)
- [96: What is the risk of letting the agent edit configuration files?](#96-what-is-the-risk-of-letting-the-agent-edit-configuration-files)
- [97: How do you debug an agent that gives a wrong answer about the code?](#97-how-do-you-debug-an-agent-that-gives-a-wrong-answer-about-the-code)
- [98: How do you handle a task that spans several days?](#98-how-do-you-handle-a-task-that-spans-several-days)
- [99: What should you check before you merge agent-written code?](#99-what-should-you-check-before-you-merge-agent-written-code)
- [100: What are good habits for using Cline or Roo Code every day?](#100-what-are-good-habits-for-using-cline-or-roo-code-every-day)

### Advanced Questions (101-150)

- [101: How do the Cline and Roo Code agent loops work internally?](#101-how-do-the-cline-and-roo-code-agent-loops-work-internally)
- [102: Why does the system prompt matter so much for these agents?](#102-why-does-the-system-prompt-matter-so-much-for-these-agents)
- [103: How does a tool call get parsed and checked?](#103-how-does-a-tool-call-get-parsed-and-checked)
- [104: How does the cache affect cost on long tasks?](#104-how-does-the-cache-affect-cost-on-long-tasks)
- [105: What is the trade-off between a long context and a cheap model?](#105-what-is-the-trade-off-between-a-long-context-and-a-cheap-model)
- [106: How would you design a safe approval policy for a team?](#106-how-would-you-design-a-safe-approval-policy-for-a-team)
- [107: How do you protect the project from prompt injection?](#107-how-do-you-protect-the-project-from-prompt-injection)
- [108: What is the risk of an MCP server with write access?](#108-what-is-the-risk-of-an-mcp-server-with-write-access)
- [109: How do you scope credentials for an MCP server?](#109-how-do-you-scope-credentials-for-an-mcp-server)
- [110: How does Cline decide when to compact the context?](#110-how-does-cline-decide-when-to-compact-the-context)
- [111: How do checkpoints relate to version control?](#111-how-do-checkpoints-relate-to-version-control)
- [112: How do you recover when a checkpoint restore removes work you wanted?](#112-how-do-you-recover-when-a-checkpoint-restore-removes-work-you-wanted)
- [113: How do you design a custom Roo Code mode for code review?](#113-how-do-you-design-a-custom-roo-code-mode-for-code-review)
- [114: How do you make Orchestrator subtasks reliable?](#114-how-do-you-make-orchestrator-subtasks-reliable)
- [115: How do you handle a failure in the middle of an orchestrated task?](#115-how-do-you-handle-a-failure-in-the-middle-of-an-orchestrated-task)
- [116: What is the risk of nested subtasks?](#116-what-is-the-risk-of-nested-subtasks)
- [117: How would you measure whether the agent is saving time?](#117-how-would-you-measure-whether-the-agent-is-saving-time)
- [118: How do you test the behavior of an agent workflow?](#118-how-do-you-test-the-behavior-of-an-agent-workflow)
- [119: What is a good way to share agent settings across a team?](#119-what-is-a-good-way-to-share-agent-settings-across-a-team)
- [120: How do the two extensions handle the MCP protocol?](#120-how-do-the-two-extensions-handle-the-mcp-protocol)
- [121: What is the difference between a stdio MCP server and a remote one?](#121-what-is-the-difference-between-a-stdio-mcp-server-and-a-remote-one)
- [122: How do you keep an MCP server from flooding the context?](#122-how-do-you-keep-an-mcp-server-from-flooding-the-context)
- [123: What makes a good MCP tool description?](#123-what-makes-a-good-mcp-tool-description)
- [124: How do you test an MCP server before you give it to the agent?](#124-how-do-you-test-an-mcp-server-before-you-give-it-to-the-agent)
- [125: How do you handle version drift between the extension and the model provider?](#125-how-do-you-handle-version-drift-between-the-extension-and-the-model-provider)
- [126: What is the risk of running the agent inside a remote development container?](#126-what-is-the-risk-of-running-the-agent-inside-a-remote-development-container)
- [127: How do you limit network access for an agent that uses the browser?](#127-how-do-you-limit-network-access-for-an-agent-that-uses-the-browser)
- [128: How would you design an incident response for a bad agent change?](#128-how-would-you-design-an-incident-response-for-a-bad-agent-change)
- [129: What is a good way to handle long-running commands such as a full test suite?](#129-what-is-a-good-way-to-handle-long-running-commands-such-as-a-full-test-suite)
- [130: How do you detect when the agent is looping?](#130-how-do-you-detect-when-the-agent-is-looping)
- [131: How do you handle a model that refuses a request?](#131-how-do-you-handle-a-model-that-refuses-a-request)
- [132: How should you think about the data sent to the model provider?](#132-how-should-you-think-about-the-data-sent-to-the-model-provider)
- [133: How would you explain the agent's cost to a manager?](#133-how-would-you-explain-the-agents-cost-to-a-manager)
- [134: What is the risk of letting the agent update dependencies?](#134-what-is-the-risk-of-letting-the-agent-update-dependencies)
- [135: How do you handle an agent change that passes tests but breaks the product?](#135-how-do-you-handle-an-agent-change-that-passes-tests-but-breaks-the-product)
- [136: How do you make the agent respect performance limits?](#136-how-do-you-make-the-agent-respect-performance-limits)
- [137: How do you let the agent work on accessibility?](#137-how-do-you-let-the-agent-work-on-accessibility)
- [138: What is a good way to handle migrations with the agent?](#138-what-is-a-good-way-to-handle-migrations-with-the-agent)
- [139: How do you keep a shared rules file from growing too large?](#139-how-do-you-keep-a-shared-rules-file-from-growing-too-large)
- [140: What is the difference between a rule and a tool?](#140-what-is-the-difference-between-a-rule-and-a-tool)
- [141: How do you choose between Cline and Roo Code for a team?](#141-how-do-you-choose-between-cline-and-roo-code-for-a-team)
- [142: What is a common mistake when a team first uses these agents?](#142-what-is-a-common-mistake-when-a-team-first-uses-these-agents)
- [143: How do you handle a conflict between the agent's change and a teammate's change?](#143-how-do-you-handle-a-conflict-between-the-agents-change-and-a-teammates-change)
- [144: What does a good audit trail for agent work look like?](#144-what-does-a-good-audit-trail-for-agent-work-look-like)
- [145: How do you make the agent's output match a design system?](#145-how-do-you-make-the-agents-output-match-a-design-system)
- [146: How would you handle the agent in a regulated environment?](#146-how-would-you-handle-the-agent-in-a-regulated-environment)
- [147: What is the effect of a very large file on the agent?](#147-what-is-the-effect-of-a-very-large-file-on-the-agent)
- [148: How do you decide whether a task suits an agent at all?](#148-how-do-you-decide-whether-a-task-suits-an-agent-at-all)
- [149: How do you keep the agent's plan and the final code in sync?](#149-how-do-you-keep-the-agents-plan-and-the-final-code-in-sync)
- [150: What would you tell a new team about using Cline or Roo Code well?](#150-what-would-you-tell-a-new-team-about-using-cline-or-roo-code-well)

---

# Easy Questions (1-50)

## 1: What is Cline?

Cline is an open source AI coding agent that runs as a VS Code extension. You describe a task in plain language, and Cline reads files, edits code, runs terminal commands and can use a browser to check its work. Each step asks for your approval unless you turn on auto-approve for that kind of action.

## 2: What is Roo Code and how is it related to Cline?

Roo Code is another open source AI coding agent for VS Code. It started as a fork of Cline, so the two share a similar layout, approval flow and tool set. Roo Code adds more built-in modes, such as Architect and Orchestrator, and more per-mode settings.

## 3: How do you install Cline and Roo Code?

Both are available in the VS Code Marketplace. Open the Extensions view, search for the name, and click Install. After that, you open the extension from the activity bar, add an API provider or sign in, and start a task.

## 4: What does Cline's Plan mode do?

Plan mode is for thinking before doing. Cline reads the project, asks questions and proposes a plan, but it does not change files or run commands in this mode. Many people use it to agree on an approach before they switch to Act mode.

## 5: What does Cline's Act mode do?

Act mode lets Cline carry out the work. It can create and edit files, run terminal commands, use the browser and call MCP tools, subject to your approval settings. You usually switch to Act mode after the plan from Plan mode looks right.

## 6: What are the built-in modes in Roo Code?

Roo Code ships with Code, Architect, Ask, Debug and Orchestrator. Each mode has its own system prompt and set of allowed tools. You pick a mode from the mode selector, and Roo can switch modes on its own during a task when it needs a different kind of help.

## 7: How does Roo Code's Code mode differ from Ask mode?

Code mode is the general mode for writing and changing code. It can edit files and run commands. Ask mode is for questions about the project, such as explaining a function or a design choice. It answers from the code and does not change anything.

## 8: What is the Architect mode in Roo Code?

Architect mode focuses on planning and design. It helps you map out how a feature should work, which files it touches and what steps come next. It is a good mode to use before you start coding a large change.

## 9: What is the Debug mode in Roo Code?

Debug mode is for finding the cause of a bug. It helps you narrow down the problem, add logging, check hypotheses and test a fix. It works best when you give it the error message, the steps to reproduce the problem and any relevant logs.

## 10: What does bring your own API key mean for these extensions?

Both extensions are free to install, but they do not include a model. You connect them to a model provider with your own API key, so you pay that provider for the tokens you use. This is why many users watch the cost of each task.

## 11: Which model providers can you connect to?

Both extensions support many providers, including Anthropic, OpenAI, Google Gemini, OpenRouter and local servers such as Ollama. The exact list changes over time, so check the provider settings in the extension. You can also use the OpenAI compatible option for a server that speaks the same API.

## 12: What is a checkpoint in Cline?

A checkpoint is a saved snapshot of your workspace taken as Cline works. It lets you go back to an earlier state if a change goes wrong. Checkpoints are separate from your own git commits, so you do not need to commit to use them.

## 13: How do you restore a checkpoint in Cline?

Each step in the task history shows a checkpoint marker, and you can click the restore option on that step. Cline can restore the files, the chat history, or both. Use the restore option when Cline has made changes you do not want, and then give it new instructions.

## 14: What can you reference with the @ mention in Cline?

The @ mention lets you add context to a message. You can mention a file, a folder, the current problems list in VS Code, a URL, or a git commit or diff. Cline reads the referenced content and includes it in the context for that step.

## 15: What is auto-approve?

Auto-approve is a set of settings that lets Cline run certain actions without asking you first. You can turn on categories such as reading files, editing files, running safe commands or using the browser. Turning on more categories makes Cline faster, but it also means you review fewer steps.

## 16: What is YOLO mode in Cline?

YOLO mode is the setting that auto-approves everything, including file edits, terminal commands, browser actions, MCP tools and mode switches. It is the fastest option and the riskiest one. Most people only use it in a throwaway project or inside a container.

## 17: What is the clinerules file used for?

The clinerules file holds instructions that Cline reads at the start of each task. You use it for project rules, such as the test command, the coding style or the folders to avoid. Cline also supports a folder of rule files, so you can split long instructions into several files.

## 18: Where do custom instructions go in Cline?

You can add custom instructions in the extension settings. They apply across all projects, so they suit general preferences such as writing style or a preferred language. Project rules belong in the clinerules files because they live with the code.

## 19: What is an MCP server in the context of Cline?

MCP stands for Model Context Protocol. An MCP server gives Cline extra tools, such as access to a database, a ticket system or a documentation site. Cline connects to the server and lists its tools, so the agent can call them during a task.

## 20: How does Cline ask for approval before it edits a file?

When Cline wants to write a file, it shows a diff view that lists the changes. You can accept the change, reject it, or edit the proposed text before you accept it. This review step is the main safety net when auto-approve is off.

## 21: What is the rules folder in Roo Code?

Roo Code reads rule files from a folder named .roo in the project. Files in the shared rules folder apply to every mode. Files in a rules folder named after a mode apply only to that mode, so you can give Architect mode different guidance from Code mode.

## 22: What does the rooignore file do?

The rooignore file tells Roo Code which files it must not read or change. It uses the same kind of patterns as a gitignore file. This is useful for secrets, large generated files and vendor folders.

## 23: What does the clineignore file do?

The clineignore file works like rooignore, but for Cline. It lists files and folders that Cline should not access. Use it to keep the agent away from credentials, build output and other files that add noise to the context.

## 24: What is a task in Cline or Roo Code?

A task is one request from you and everything the agent does to complete it. Each task has its own chat history, token usage and cost. Starting a new task is a good way to clear the context when the old chat has grown long.

## 25: What is the context window and why does it matter for these agents?

The context window is the amount of text the model can read at one time. Everything the agent sees, including your messages, file contents and tool results, uses that space. When a task grows large, the agent can lose track of earlier details, so it helps to keep tasks focused.

## 26: What does Cline's file read tool do?

The read tool lets Cline open a file and read its text. Cline can read a whole file or part of one. Reading is usually safe to auto-approve because it does not change anything on disk.

## 27: What does Cline's edit tool do?

The edit tool changes a file. Cline shows the proposed change in a diff, and you can review it before the file is saved. Edits can be auto-approved, but many people keep them manual while they learn the agent.

## 28: What does Cline's command tool do?

The command tool runs a command in a terminal inside VS Code. Cline sends the command, waits for the output and then reads the result. Commands can change your system, so they need the most careful approval settings.

## 29: What does it mean that Cline can use a browser?

Cline can open a browser, click, type and take a screenshot. This lets it test a web app it has just changed, look at the result and fix visual bugs. Browser actions need approval unless you enable them in auto-approve.

## 30: What is the Plan and Act toggle used for?

The toggle switches the agent between planning and doing. You can use Plan mode to review the approach, then switch to Act mode when you want Cline to make changes. Switching modes keeps the same task and its history.

## 31: What does Roo Code's Ask mode return?

Ask mode returns an answer in the chat and does not change project files. It is useful for learning a codebase or checking how something works before you ask for a change. You can switch to Code mode later to make the change.

## 32: What is an API configuration profile in Roo Code?

A profile stores a set of model and provider settings under one name. You can make one profile for a fast, cheap model and another for a slower, stronger model. Roo Code can use a different profile for each mode.

## 33: Why would you pick a cheaper model for one mode and a stronger one for another?

Planning and asking questions often need less power than writing a tricky change. You can save cost by using a smaller model for Ask or Architect and a larger one for Code or Debug. This gives you control over spend without changing how the agent works.

## 34: What does the task history show?

The task history lists past tasks with their titles, dates and cost. You can open one to see the chat and the steps the agent took. This makes it easy to return to earlier work or copy a useful prompt.

## 35: What are the main tokens and cost figures shown in the extension?

The extension shows input tokens, output tokens and cache usage for each task. It also shows the estimated cost from the provider's price list. Tokens cost more when the context is large, so a long task can get expensive quickly.

## 36: What is prompt caching and why do these agents use it?

Prompt caching stores the start of a prompt so the provider does not need to process it again on every step. Agents send the same system prompt and file contents many times, so caching lowers both cost and wait time. Cache support depends on the provider and model.

## 37: What is a diff view?

A diff view shows the old text and the new text side by side, with the changed lines marked. Cline and Roo Code use it to show proposed edits. You can read the diff before you accept the change.

## 38: What does it mean to reject a change?

Rejecting a change tells the agent not to write that edit to disk. The agent gets feedback that you said no and usually tries a different approach. Rejecting is a quick way to stop a change that goes in the wrong direction.

## 39: Can Cline work with a git repository?

Yes. Cline can read the git status, view diffs and run git commands when you approve them. The @ mention can also point to a commit or a diff, which gives the agent that history as context.

## 40: Should you commit your own work before you start a big task?

Yes, it is a good habit. A commit gives you a clean point to return to with git, in addition to the extension's checkpoints. It also makes the agent's changes easy to review in one diff.

## 41: What is the Problems panel and how do the agents use it?

The Problems panel lists errors and warnings from VS Code and its language tools. You can add the current problems to a message with the @ mention. This lets the agent see compiler or lint errors without you copying them.

## 42: What does a new chat do in Cline?

Starting a new task gives Cline an empty history. Earlier context is not sent to the model, so the agent does not carry old details forward. You use a new task when the current one is too long or covers a different topic.

## 43: What is the purpose of the slash commands in Cline?

Slash commands are short words that start an action, such as starting a new task or compacting a long chat. They save typing and help you control the context. The list of commands can change between releases, so check the chat input for what your version supports.

## 44: What is context compaction?

Compaction shortens a long chat by summarizing earlier steps, so the agent can keep working without hitting the context limit. You lose some detail, so check the summary before you continue. It is a useful step on long tasks.

## 45: What is the first thing you should check after installing a new agent?

Check the provider settings, the model and the approval settings. A wrong model can make the output weaker or more expensive. Auto-approve settings should start on the cautious side, and you can loosen them later.

## 46: Why do these agents ask for permission to run commands?

Commands can delete files, install packages or send data over the network. The approval step lets you see the exact command before it runs. This is the main protection against an agent doing something you did not expect.

## 47: What does a timeout or failed command look like in the chat?

The agent shows the command, the exit code and the output in the chat. If the command does not finish in time, the agent reports that it stopped waiting. You can then ask it to retry, use a different command or stop the task.

## 48: Can you stop an agent in the middle of a task?

Yes. You can press the cancel button in the chat to stop the current step. The agent keeps the history so far, which lets you give new instructions and continue from the same point.

## 49: What is the difference between a file change and a checkpoint?

A file change is one edit to one file. A checkpoint is a saved state of the whole workspace at a moment in time. You can review a single change, but a checkpoint lets you roll back several changes together.

## 50: What is a good first task to try with Cline or Roo Code?

Pick a small, low-risk task in a project you know well, such as adding a unit test to an existing function or fixing one lint error. Ask for a plan first, then let the agent make the change. Review each diff so you learn how the agent behaves.

# Moderate Questions (51-100)

## 51: How do you write a good clinerules file?

Keep it short and specific. Put in the commands to build and test the project, the folders that hold source code, and the rules the team already follows. Avoid long essays, because every line is sent to the model on each step and uses context.

## 52: How do you scope a rule to one part of a project?

Cline lets you keep several rule files in a folder, and you can turn each file on or off. Name the files by topic, such as api-rules.md or testing-rules.md, so you can enable only the set that matches the task. Keeping rules narrow keeps the context small.

## 53: How do Roo Code rules differ between shared and mode-specific folders?

Shared rules apply to every mode and live in the main rules folder. Mode-specific rules live in a folder named after the mode slug. Roo Code loads both sets when that mode is active, so the mode rules add to the shared ones.

## 54: How do you create a custom mode in Roo Code?

You open the mode settings and create a new mode with a name, a slug, a role definition and a list of tool groups it may use. Project modes are stored in a project file, and global modes apply to every project. You can then assign it a profile so it uses the model you want.

## 55: Why would you limit the tools a custom mode can use?

A reviewer mode, for example, should read code and comment on it, but it should not edit files. Limiting tools makes the mode safer and keeps its job clear. Roo Code lets you pick groups such as read, edit, command and browser for each mode.

## 56: What is the Orchestrator mode in Roo Code?

Orchestrator mode breaks a large task into smaller subtasks and gives each one to a mode that fits, such as Code or Debug. It collects the results and decides the next step. The Orchestrator itself does not write project files, so the actual edits happen in the subtask modes.

## 57: What were Boomerang tasks in Roo Code?

Boomerang tasks is the older name for the idea behind Orchestrator. The orchestrator sent work to a specialist mode and got the result back, like a boomerang. Newer Roo Code releases use the Orchestrator name in the docs.

## 58: When should you use a subtask instead of one long chat?

Use a subtask when the work is separate enough to finish alone, such as writing tests for one module while you refactor another. Each subtask has its own context, so it does not fill the parent chat. The parent receives a summary, which keeps the main task clear.

## 59: How do you set up MCP servers in Cline?

Open the MCP settings in the extension and add a server by name, with the command and arguments that start it. The configuration is saved to a JSON file in the extension settings. Cline starts the server when it needs the tools and lists what it finds.

## 60: What does a typical MCP server entry look like?

An entry names the command to run, its arguments and any environment variables it needs. Here is an example for a filesystem server.

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/me/projects"
      ],
      "env": {},
      "disabled": false
    }
  }
}
```

## 61: How do you keep secrets out of MCP server configs?

Do not put tokens in the JSON file that you share or commit. Read them from environment variables or a secret manager, and pass them to the server through the env block. Keep the config file out of git.

## 62: What does auto-approve for MCP tools do?

Each MCP server can have its own list of tools that run without approval. This is useful for read-only tools, such as a search tool. Keep write tools behind approval, because they can change data outside the project.

## 63: What happens when an MCP server fails to start?

Cline shows an error in the MCP section and does not list the server's tools. Check the command, the path and the Node or Python version the server needs. Run the same command in a terminal to see the full error.

## 64: How do you use a local model with Cline or Roo Code?

Run a local server such as Ollama or LM Studio, then pick the local provider in the settings and enter the base URL and model name. Local models are free to run but often weaker at tool use. Start with a model that supports function calling.

## 65: Why does a weaker model often fail at agent tasks?

Agents need the model to pick the right tool, format the arguments correctly and read long results. A smaller model may skip steps, invent file names or repeat the same command. Test the model on a small task before you give it a large one.

## 66: What is a context window limit error, and what do you do about it?

The error means the chat plus the new content is larger than the model can read. You can start a new task, compact the old chat or narrow the files you reference. Using a model with a larger window helps, but it also costs more.

## 67: How does @ mention for a folder help the agent?

A folder mention gives the agent a list of files in that folder. The agent can then choose which files to read rather than reading the whole project. Use it with a specific folder to keep the context small.

## 68: What is the codebase indexing feature in Roo Code?

Roo Code can index your code with embeddings, so it can search by meaning rather than exact text. This helps when you do not know the file name. Indexing needs an embedding provider and a vector store, so it is set up separately from the chat model.

## 69: What do you do if the agent keeps editing the same file in circles?

Stop the task and ask it to explain what it thinks is wrong. Then restore a checkpoint, give a clear instruction with the expected result and start again. Repeated edits usually mean the instruction is vague or the test is failing for a reason the agent does not see.

## 70: How do you run a test as part of the agent's work?

Put the test command in the rules file, such as npm test, and ask the agent to run it after each change. Approve the command in the chat so the agent can read the result. The agent can then fix the failure and run the test again.

## 71: How do you let the agent use a browser to test a web app?

Start the dev server in a terminal and give the URL to the agent. It can open the browser, click through the page, read the console and take screenshots. Make sure browser actions are approved, and close the browser after the test.

## 72: What is a good way to review a large set of agent changes?

Review the diff in small groups, starting with the files that matter most. Run the tests and the linter before you accept the change. A checkpoint helps if you decide that part of the work should be undone.

## 73: How do you keep a long task from drifting?

Write the goal, the constraints and the done condition at the start of the task. Ask the agent to update a short progress file as it goes. This gives the agent a stable place to check, even after the chat grows long.

## 74: What is a Memory Bank in Cline?

Memory Bank is a set of Markdown files that store the project context, the current progress and the decisions made so far. The agent reads these files at the start of each task, so it does not need the full history. Cline's docs describe it as a way to keep context across sessions.

## 75: How do you set up a Memory Bank?

Copy the setup instructions from the docs into a clinerules file, or into the custom instructions. Then ask the agent to initialize the memory bank. The agent creates the files and updates them as the work moves on.

## 76: What is the difference between checkpoints and Memory Bank?

Checkpoints save the state of the code, so you can roll back files. Memory Bank saves the project knowledge, such as decisions and progress. You need both if you want to undo a change and keep the reasons for the work.

## 77: How do you use the agent with an existing team workflow?

Put the project rules in the repository, so every team member gets the same context. Add a rules file that mentions the branch, the code review process and the test commands. Keep personal preferences in your own settings, not in the shared files.

## 78: What is the best way to use the agent for a bug fix?

Give the agent the error message, the steps to reproduce it and the file you think is involved. Ask it to write a failing test first, then fix the code. Check that the new test passes and the old tests still pass.

## 79: How do you ask for a refactor safely?

Ask for a plan that lists the files to change and the tests that cover them. Make the change in one step, then run the tests. Refactors go best when the behavior stays the same, so say that in the request.

## 80: Why should the agent write tests before it changes code?

A test written first shows the expected behavior in code. It also gives the agent a clear pass or fail signal after each edit. This keeps the agent from declaring success when the code is still broken.

## 81: How do you handle secrets in a project that the agent can read?

Use a rooignore or clineignore file for secret files, and keep .env files out of the context. Do not paste secrets into the chat, because they are sent to the model provider. Rotate any key that was shared by mistake.

## 82: What does the agent do with a terminal command that needs input?

Most commands should run without input. If a command prompts for a value, the agent may hang or fail. Pass flags such as --yes or set the value in an environment variable, and ask the agent to avoid interactive commands.

## 83: How do you control which model runs a particular task?

Use the model selector for the current task, or set a profile for each mode in Roo Code. This lets you use a cheap model for reading and a strong one for writing. Changing the model mid-task keeps the history but may change the output style.

## 84: How do you tell whether a task costs too much?

Watch the cost and token counts in the task header. A task that keeps rereading large files or has a long chat will cost more. Trim the context, use smaller files and start a fresh task when the old one has grown.

## 85: What are the trade-offs of using auto-approve for reads but not for edits?

Reads are safe and speed up the work, so the agent can explore freely. Edits need your review because they change the code you keep. This split gives you speed without losing the chance to check changes.

## 86: What is a safe way to try YOLO mode?

Use a fresh branch in a disposable copy of the project, or run the agent inside a container or VM. Make sure there is a git commit to return to. Turn YOLO mode off when you are done.

## 87: How does Cline handle a mistake it made earlier in the task?

The agent sees the error in the tool result and tries to fix it. Cline also counts repeated mistakes and stops to ask you for help after a set number. You can then give it a hint or restore a checkpoint.

## 88: How do you use the agent with a monorepo?

Mention the package you want to change, and add rules for each package folder. Keep the rules narrow so the agent does not read the whole repository. Run the tests for that package only, then run the wider suite at the end.

## 89: What is the best way to write the first prompt for a new feature?

State the goal, the users, the files you expect to touch and the done condition. Ask for a plan first. A clear prompt reduces the number of back-and-forth steps and keeps the cost down.

## 90: How do you check that the agent followed the project's style?

Run the linter and the formatter after the change. Ask the agent to read the style rules before it edits code. Review the diff for naming, file layout and comments that do not match the rest of the code.

## 91: What is a typical use of a custom Roo Code mode for documentation?

A docs mode can read the code and write Markdown files, but it cannot run commands or change source files. You give it rules about the tone and the structure of the docs. This keeps documentation changes separate from code changes.

## 92: How do you give the agent access to an internal API?

Write an MCP server that wraps the API, with tools for each safe operation. Add the server to the MCP settings and put the token in its environment. Keep write operations behind approval.

## 93: What is a common reason an MCP tool call fails?

The most common reason is a wrong argument name or type. The tool schema lists each argument and its type, so check that the agent uses those names. Another cause is a server that has crashed, which you can see in the MCP settings.

## 94: How do you update the agent's rules when the team changes a standard?

Edit the rules file in the repository and commit the change. Tell the team in the pull request description so they know why the agent behaves differently. Review old tasks for steps that followed the old standard.

## 95: How do you keep prompts from repeating the same instructions?

Move the repeated instructions into the rules files. A short prompt that refers to the rules is cheaper and easier to read. You can still add task-specific detail in the chat.

## 96: What is the risk of letting the agent edit configuration files?

A small change to a build or CI file can break the whole project. Config files also control secrets and deployment settings. Require manual approval for these files, or keep them out of the agent's scope.

## 97: How do you debug an agent that gives a wrong answer about the code?

Ask it to show the file and the lines it used, then check them yourself. If it read the wrong file, point it to the right one with an @ mention. Wrong answers often come from a stale or missing part of the context.

## 98: How do you handle a task that spans several days?

Use the Memory Bank or a progress file, and finish each day with a short status note. Start the next day with a new task that reads the note. This keeps the context small and the progress clear.

## 99: What should you check before you merge agent-written code?

Read the diff, run the tests and the linter, and check the new code for security problems. Make sure the change matches the ticket and that no secrets were added. Treat the agent's output the same way you treat a junior developer's pull request.

## 100: What are good habits for using Cline or Roo Code every day?

Keep tasks small and focused, and start a new task when the context grows. Use Plan or Architect mode first for bigger changes. Review every diff, run the tests and keep approval settings tight until you trust the agent on a task.

# Advanced Questions (101-150)

## 101: How do the Cline and Roo Code agent loops work internally?

Each step sends the system prompt, the rules, the chat history and the tool results to the model. The model replies with text or a tool call. The extension runs the tool, adds the result to the history and repeats until the model finishes or asks you a question.

## 102: Why does the system prompt matter so much for these agents?

The system prompt defines the tools, the rules for editing, and the expected format of each reply. Roo Code changes the system prompt per mode, which is how Architect and Debug behave differently. A weak prompt leads to tool misuse, so these extensions tune their prompts closely to each model.

## 103: How does a tool call get parsed and checked?

The model writes a tool call in the format the provider expects, either as a native function call or as structured text. The extension validates the name and arguments before it runs anything. If the call is malformed, the extension sends an error back so the model can try again.

## 104: How does the cache affect cost on long tasks?

Each step sends most of the same prefix again, so cached input is much cheaper than fresh input. A stable system prompt and rules file keep the cache hit rate high. Changing an early part of the prompt, such as reordering rules, breaks the cache and raises the cost.

## 105: What is the trade-off between a long context and a cheap model?

A long context gives the model more detail but costs more and can slow the reply. A cheap model with a short context may miss details or repeat work. The right choice depends on the task, and many teams switch models between planning and editing.

## 106: How would you design a safe approval policy for a team?

Turn on auto-approve for reads, and keep edits and commands manual on shared machines. Allow only the MCP tools that are read-only by default, and put the approval settings in a team guide. Review the policy each quarter as the team trusts the agent more.

## 107: How do you protect the project from prompt injection?

Treat text from web pages, issues and MCP tool results as untrusted. An attacker can hide instructions in a README or a web page that the agent reads. Keep command approval on, restrict the tools per mode and do not let the agent act on instructions that appear in fetched content without your check.

## 108: What is the risk of an MCP server with write access?

A write tool can change data in a database, ticket system or cloud account without a diff to review. If the agent is tricked by injected text, the damage happens right away. Use read-only tokens where you can, and scope every write tool to the smallest set of actions.

## 109: How do you scope credentials for an MCP server?

Create a token with the least permissions the server needs, and store it in an environment variable. Use separate tokens for development and production. Rotate the token on a schedule and after any suspected leak.

## 110: How does Cline decide when to compact the context?

Cline watches how full the context is and summarizes older steps when it gets close to the limit. The summary keeps the goal, the decisions and the open items. Details like exact error output can be lost, so restate them if the agent needs them.

## 111: How do checkpoints relate to version control?

Checkpoints are a separate, extension-level history of workspace states. They do not replace git, because they are not shared with the team and they are not designed for code review. Commit the work in git for history, and use checkpoints for quick rollbacks while you work.

## 112: How do you recover when a checkpoint restore removes work you wanted?

Check whether the git history or a local backup holds the file. Restore the file from git if it was committed, then compare it to the checkpoint. Go forward from there, and commit more often next time.

## 113: How do you design a custom Roo Code mode for code review?

Give the mode a role that asks for correctness, security and style checks, and limit it to read and comment tools. Add rules that describe the team's standards and the format of a review. Test the mode on a few past pull requests before you rely on it.

## 114: How do you make Orchestrator subtasks reliable?

Write clear subtask descriptions with inputs, outputs and the done condition. Make each subtask small enough to check on its own. Ask the orchestrator to verify each result before it moves on, so mistakes do not spread.

## 115: How do you handle a failure in the middle of an orchestrated task?

Look at the subtask that failed and read its result summary. Fix the input or the rules, then rerun that subtask rather than the whole task. Keep the orchestrator's plan in a file so the rerun uses the same goal.

## 116: What is the risk of nested subtasks?

Each level adds its own context and cost, and errors can compound. A subtask may also misread the goal from a vague parent summary. Keep the nesting shallow and pass only the details each subtask needs.

## 117: How would you measure whether the agent is saving time?

Track the time from task start to a merged change, along with the number of review rounds and reverted changes. Compare these numbers with the same kind of task done by hand. Include the cost per task, because a fast agent that costs too much may not be a win.

## 118: How do you test the behavior of an agent workflow?

Write a set of small tasks with known answers, such as a bug with a known fix or a rename in a sample repository. Run the agent on them with a fixed model and rules, and score the results. Repeat the test when you change the rules or the model.

## 119: What is a good way to share agent settings across a team?

Store the rules files, mode definitions and MCP config templates in the repository. Keep secrets out of the shared files and let each developer add their own tokens. Document the setup in the project README so new people can start quickly.

## 120: How do the two extensions handle the MCP protocol?

Both act as MCP clients. They start the configured servers, call the list of tools and send tool calls with arguments that match the tool schema. Each extension keeps its own settings file, so you configure the servers in each one.

## 121: What is the difference between a stdio MCP server and a remote one?

A stdio server runs as a local process, and the extension talks to it through standard input and output. A remote server runs elsewhere and is reached over HTTP. Local servers can read your files directly, so their access rules need the same care as the agent itself.

## 122: How do you keep an MCP server from flooding the context?

Make each tool return only what the agent needs, with pagination and short summaries. A tool that returns a full database dump will fill the window in one call. Add a limit argument and document it in the tool description.

## 123: What makes a good MCP tool description?

The description tells the model when to use the tool and what the arguments mean. It should be short, specific and free of marketing text. Models pick tools based on these descriptions, so a vague one leads to wrong calls.

## 124: How do you test an MCP server before you give it to the agent?

Call each tool from a test script with valid and invalid inputs. Check the error messages, the output size and the timing. Then connect the server to the agent and run one small task that uses each tool.

## 125: How do you handle version drift between the extension and the model provider?

Pin the model name you use in each profile, and check the provider's notes when they retire a model. Test the agent after an extension update, because prompts and tool formats can change. Keep a short list of known good settings for the team.

## 126: What is the risk of running the agent inside a remote development container?

The agent gets the same access as the container, including its network and mounted volumes. Mount only the project folder, not your home folder, and keep secrets out of the container. Treat the container as the boundary you rely on for safety.

## 127: How do you limit network access for an agent that uses the browser?

Run the browser in a sandbox or a container with an allowlist for the domains you need. Block access to internal networks and cloud metadata endpoints. Log the URLs the browser visits so you can audit them later.

## 128: How would you design an incident response for a bad agent change?

Stop the task, restore the checkpoint and revert the commit if it was merged. Check the logs and the diff for any secret or data that left the machine. Update the rules and approval settings so the same change cannot pass again without review.

## 129: What is a good way to handle long-running commands such as a full test suite?

Ask the agent to run the suite in a terminal and read the summary, not the whole output. Set a timeout, and split the suite by package if it is slow. Long output fills the context, so keep only the failing lines.

## 130: How do you detect when the agent is looping?

Watch for the same tool call with the same arguments repeated in the chat. A rising cost with no progress in the diff is another sign. Stop the task, check the last tool result and give the agent a new plan.

## 131: How do you handle a model that refuses a request?

Read the refusal, because it can mean the request touches a restricted area. Rephrase the task in terms of the code change, and check that the task itself is allowed. If a request is valid, ask the provider or your team about the right model for that use.

## 132: How should you think about the data sent to the model provider?

Every file, command output and tool result sent in a task goes to the provider you chose. Read the provider's data policy and check whether it trains on your data. For private code, use a provider or a local model that meets your rules.

## 133: How would you explain the agent's cost to a manager?

Give the cost per completed task, not per token, and compare it with the time saved. Show the mix of models used and the share of tasks that needed a rerun. A simple table with three numbers usually makes the case.

## 134: What is the risk of letting the agent update dependencies?

A new version can break the build, change the API or add a security issue. The agent may not see the changelog or the audit output. Ask for a plan, run the tests and review the lock file diff before you accept the change.

## 135: How do you handle an agent change that passes tests but breaks the product?

Tests only check what someone wrote down. Add a test that covers the broken behavior, then fix the code. Review the change with a person who knows the product, because the agent does not see the whole business context.

## 136: How do you make the agent respect performance limits?

State the limits in the rules, such as the maximum query count or the bundle size. Add a check to the test suite that fails when the limit is passed. The agent will then see the failure and fix it.

## 137: How do you let the agent work on accessibility?

Add the accessibility rules to the rules file, and point the agent to the testing tool your team uses. Ask it to check labels, focus order and contrast in the changed components. Review the result with a screen reader or a manual check.

## 138: What is a good way to handle migrations with the agent?

Write the migration plan first, including the rollback step. Ask the agent to write the migration and a test against a copy of the data. Review the SQL by hand, because a wrong migration can lose data.

## 139: How do you keep a shared rules file from growing too large?

Review it every few months and remove rules that the code already enforces, such as lint rules. Move long guides into linked docs that the agent reads only when needed. Keep the file short enough that a new person can read it in a minute.

## 140: What is the difference between a rule and a tool?

A rule is text the model reads and tries to follow. A tool is an action the extension runs for the model. Rules guide behavior, but tools are the only way to change the project or fetch new data.

## 141: How do you choose between Cline and Roo Code for a team?

Compare the modes, the approval controls, the MCP support and the team's habits. Roo Code offers more modes and per-mode profiles, which suits teams that want role-based agents. Cline has a simpler set of modes, which suits teams that want a focused workflow. Test both on the same task before you pick one.

## 142: What is a common mistake when a team first uses these agents?

Teams often give the agent large vague tasks and turn on auto-approve for everything. The result is a large diff that nobody reviewed. Start with small tasks, keep approvals on and grow the scope as the team learns.

## 143: How do you handle a conflict between the agent's change and a teammate's change?

Treat the agent like any other contributor. Pull the latest code, ask the agent to rebase or merge with a clear summary of the conflict, and review the result. Do not let the agent resolve conflicts without a human check.

## 144: What does a good audit trail for agent work look like?

It has the task prompt, the rules version, the model used, the tool calls and the final diff. Store it with the pull request, so reviewers can see how the change was made. Keep it free of secrets and personal data.

## 145: How do you make the agent's output match a design system?

Put the component names, tokens and examples in the rules or in an MCP server that serves the design system. Ask the agent to reuse existing components rather than create new ones. Review the result in a browser before it merges.

## 146: How would you handle the agent in a regulated environment?

Use a provider that meets the rules for data location and retention, and disable features that send data you cannot share. Keep approval on for all writes and log every tool call. Get the security team to review the setup before you roll it out.

## 147: What is the effect of a very large file on the agent?

A large file can fill the context and push out the rest of the task. The agent may read only part of it or miss important lines. Use a search, a line range or a summary instead of reading the whole file.

## 148: How do you decide whether a task suits an agent at all?

Good tasks are clear, testable and limited in scope. Poor tasks involve unclear product decisions, fragile legacy code without tests or security-sensitive design. Use the agent for the work you can check, and do the rest yourself.

## 149: How do you keep the agent's plan and the final code in sync?

Ask the agent to update the plan file when it changes the approach, and to list what it actually did at the end. Compare the list with the diff. Mismatches show where the agent skipped a step or added work that was not planned.

## 150: What would you tell a new team about using Cline or Roo Code well?

Start small, keep approvals on and review every diff. Write short rules files, use the right mode for each job and test the setup before you trust it with bigger tasks. Watch the cost and the time saved, and update the team guide as the tools change.
