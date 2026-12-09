# Coding Agents Architecture Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers refer to Claude Code, OpenAI Codex (the local CLI and the cloud agent), Cursor, GitHub Copilot coding agent, Aider, OpenHands and SWE-agent. These tools change often, so check the official docs before you rely on a specific setting, file name or command.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a coding agent?](#1-what-is-a-coding-agent)
- [2: How is a coding agent different from a code completion tool?](#2-how-is-a-coding-agent-different-from-a-code-completion-tool)
- [3: What is the agent loop?](#3-what-is-the-agent-loop)
- [4: What does the model see on each turn of the loop?](#4-what-does-the-model-see-on-each-turn-of-the-loop)
- [5: What is a tool call?](#5-what-is-a-tool-call)
- [6: Which tools do most coding agents have?](#6-which-tools-do-most-coding-agents-have)
- [7: What is the difference between str_replace edits and whole-file writes?](#7-what-is-the-difference-between-str_replace-edits-and-whole-file-writes)
- [8: Why do coding agents prefer exact-match edits?](#8-why-do-coding-agents-prefer-exact-match-edits)
- [9: What is a unified diff, and why do some agents use it?](#9-what-is-a-unified-diff-and-why-do-some-agents-use-it)
- [10: Why is rewriting a whole file expensive?](#10-why-is-rewriting-a-whole-file-expensive)
- [11: What is grep and why do coding agents use it?](#11-what-is-grep-and-why-do-coding-agents-use-it)
- [12: What is ripgrep?](#12-what-is-ripgrep)
- [13: What is a repository map?](#13-what-is-a-repository-map)
- [14: What is an embeddings index in a coding agent?](#14-what-is-an-embeddings-index-in-a-coding-agent)
- [15: What is a context window?](#15-what-is-a-context-window)
- [16: What is CLAUDE.md?](#16-what-is-claudemd)
- [17: What is AGENTS.md?](#17-what-is-agentsmd)
- [18: How do CLAUDE.md and AGENTS.md differ?](#18-how-do-claudemd-and-agentsmd-differ)
- [19: What is shell execution in a coding agent?](#19-what-is-shell-execution-in-a-coding-agent)
- [20: Why do coding agents run tests?](#20-why-do-coding-agents-run-tests)
- [21: What is a sandbox in a coding agent?](#21-what-is-a-sandbox-in-a-coding-agent)
- [22: What is a permission prompt?](#22-what-is-a-permission-prompt)
- [23: What is a git worktree?](#23-what-is-a-git-worktree)
- [24: What is a subagent?](#24-what-is-a-subagent)
- [25: What is compaction?](#25-what-is-compaction)
- [26: What is a background or cloud agent?](#26-what-is-a-background-or-cloud-agent)
- [27: What is a pull request workflow for a coding agent?](#27-what-is-a-pull-request-workflow-for-a-coding-agent)
- [28: What is Claude Code?](#28-what-is-claude-code)
- [29: What is OpenAI Codex?](#29-what-is-openai-codex)
- [30: What is Cursor?](#30-what-is-cursor)
- [31: What is GitHub Copilot coding agent?](#31-what-is-github-copilot-coding-agent)
- [32: What is Aider?](#32-what-is-aider)
- [33: What is OpenHands?](#33-what-is-openhands)
- [34: What is SWE-agent?](#34-what-is-swe-agent)
- [35: What is a tool schema?](#35-what-is-a-tool-schema)
- [36: Why must an agent read a file before editing it?](#36-why-must-an-agent-read-a-file-before-editing-it)
- [37: Why should tool errors be sent back to the model?](#37-why-should-tool-errors-be-sent-back-to-the-model)
- [38: What role does a linter play in agent feedback?](#38-what-role-does-a-linter-play-in-agent-feedback)
- [39: What is a test feedback loop?](#39-what-is-a-test-feedback-loop)
- [40: What is the difference between ask mode and auto mode?](#40-what-is-the-difference-between-ask-mode-and-auto-mode)
- [41: What is plan mode?](#41-what-is-plan-mode)
- [42: What is a hook in Claude Code?](#42-what-is-a-hook-in-claude-code)
- [43: What is MCP in the context of coding agents?](#43-what-is-mcp-in-the-context-of-coding-agents)
- [44: What is a slash command?](#44-what-is-a-slash-command)
- [45: What is a skill in Claude Code?](#45-what-is-a-skill-in-claude-code)
- [46: What does the agent do after it finishes a change?](#46-what-does-the-agent-do-after-it-finishes-a-change)
- [47: What is a session and how does resume work?](#47-what-is-a-session-and-how-does-resume-work)
- [48: What is a token, and why does it matter for coding agents?](#48-what-is-a-token-and-why-does-it-matter-for-coding-agents)
- [49: What is the difference between a local agent and a cloud agent?](#49-what-is-the-difference-between-a-local-agent-and-a-cloud-agent)
- [50: Why do coding agents need a sandbox if they ask for permission?](#50-why-do-coding-agents-need-a-sandbox-if-they-ask-for-permission)

### Moderate Questions (51-100)

- [51: How does an agent loop decide when to stop?](#51-how-does-an-agent-loop-decide-when-to-stop)
- [52: How do you detect a repeated action in the loop?](#52-how-do-you-detect-a-repeated-action-in-the-loop)
- [53: What should a str_replace tool do when old_string appears more than once?](#53-what-should-a-str_replace-tool-do-when-old_string-appears-more-than-once)
- [54: Write a minimal str_replace edit tool in Node.js.](#54-write-a-minimal-str_replace-edit-tool-in-nodejs)
- [55: How should an edit tool handle line endings and file encoding?](#55-how-should-an-edit-tool-handle-line-endings-and-file-encoding)
- [56: How can an agent confirm that an edit applied as intended?](#56-how-can-an-agent-confirm-that-an-edit-applied-as-intended)
- [57: Why do some models do poorly with diff-based edit formats?](#57-why-do-some-models-do-poorly-with-diff-based-edit-formats)
- [58: What is fuzzy matching in an edit tool?](#58-what-is-fuzzy-matching-in-an-edit-tool)
- [59: When is grep better than an embeddings index?](#59-when-is-grep-better-than-an-embeddings-index)
- [60: What are the trade-offs of an embeddings index?](#60-what-are-the-trade-offs-of-an-embeddings-index)
- [61: How does chunking work for a code index?](#61-how-does-chunking-work-for-a-code-index)
- [62: What is hybrid search in a coding agent?](#62-what-is-hybrid-search-in-a-coding-agent)
- [63: How does Aider rank files for its repository map?](#63-how-does-aider-rank-files-for-its-repository-map)
- [64: How do you keep a code index up to date?](#64-how-do-you-keep-a-code-index-up-to-date)
- [65: How do agents exclude files they should not read?](#65-how-do-agents-exclude-files-they-should-not-read)
- [66: How would you write a shell tool in Node.js with a timeout?](#66-how-would-you-write-a-shell-tool-in-nodejs-with-a-timeout)
- [67: Should a shell tool keep one shell session or start a new one for each command?](#67-should-a-shell-tool-keep-one-shell-session-or-start-a-new-one-for-each-command)
- [68: How should an agent handle long test output?](#68-how-should-an-agent-handle-long-test-output)
- [69: What are the common sandbox options for a coding agent?](#69-what-are-the-common-sandbox-options-for-a-coding-agent)
- [70: How do permission rules work in Claude Code?](#70-how-do-permission-rules-work-in-claude-code)
- [71: What do Codex sandbox and approval settings control?](#71-what-do-codex-sandbox-and-approval-settings-control)
- [72: How do you limit risky commands in a tool that has no sandbox?](#72-how-do-you-limit-risky-commands-in-a-tool-that-has-no-sandbox)
- [73: Why do teams use subagents?](#73-why-do-teams-use-subagents)
- [74: How should a subagent return its result?](#74-how-should-a-subagent-return-its-result)
- [75: What does compaction usually keep and drop?](#75-what-does-compaction-usually-keep-and-drop)
- [76: What belongs in a CLAUDE.md or AGENTS.md file?](#76-what-belongs-in-a-claudemd-or-agentsmd-file)
- [77: Why is a hook better than a CLAUDE.md rule for some policies?](#77-why-is-a-hook-better-than-a-claudemd-rule-for-some-policies)
- [78: Why do agents use git worktrees for parallel tasks?](#78-why-do-agents-use-git-worktrees-for-parallel-tasks)
- [79: What should a team do about worktree cleanup?](#79-what-should-a-team-do-about-worktree-cleanup)
- [80: How does a background agent report its progress?](#80-how-does-a-background-agent-report-its-progress)
- [81: How does a cloud agent get the repository and dependencies?](#81-how-does-a-cloud-agent-get-the-repository-and-dependencies)
- [82: How does a coding agent use CI as feedback?](#82-how-does-a-coding-agent-use-ci-as-feedback)
- [83: What does GitHub Copilot coding agent limit by default?](#83-what-does-github-copilot-coding-agent-limit-by-default)
- [84: How do Cursor rules files work?](#84-how-do-cursor-rules-files-work)
- [85: What does Aider do with git commits?](#85-what-does-aider-do-with-git-commits)
- [86: What is Aider's architect mode?](#86-what-is-aiders-architect-mode)
- [87: How does OpenHands run a task safely?](#87-how-does-openhands-run-a-task-safely)
- [88: What is an event stream, and why does it help?](#88-what-is-an-event-stream-and-why-does-it-help)
- [89: What is the agent-computer interface in SWE-agent?](#89-what-is-the-agent-computer-interface-in-swe-agent)
- [90: Why does SWE-agent show only part of a file at a time?](#90-why-does-swe-agent-show-only-part-of-a-file-at-a-time)
- [91: How does SWE-agent handle invalid edits?](#91-how-does-swe-agent-handle-invalid-edits)
- [92: What is SWE-bench, and why do agent builders use it?](#92-what-is-swe-bench-and-why-do-agent-builders-use-it)
- [93: How can a team lower the cost of a coding agent?](#93-how-can-a-team-lower-the-cost-of-a-coding-agent)
- [94: What is prompt caching and why does it matter for agents?](#94-what-is-prompt-caching-and-why-does-it-matter-for-agents)
- [95: How should an agent truncate long tool output?](#95-how-should-an-agent-truncate-long-tool-output)
- [96: How should an agent recover when an edit keeps failing?](#96-how-should-an-agent-recover-when-an-edit-keeps-failing)
- [97: What is a todo or plan tool, and why do agents use one?](#97-what-is-a-todo-or-plan-tool-and-why-do-agents-use-one)
- [98: How do agents handle a change that touches many files?](#98-how-do-agents-handle-a-change-that-touches-many-files)
- [99: How do you evaluate a coding agent on your own team?](#99-how-do-you-evaluate-a-coding-agent-on-your-own-team)
- [100: What is a good design principle for coding agent tools?](#100-what-is-a-good-design-principle-for-coding-agent-tools)

### Advanced Questions (101-150)

- [101: How would you design a coding agent from scratch?](#101-how-would-you-design-a-coding-agent-from-scratch)
- [102: Should the agent state be an event log or a mutable object?](#102-should-the-agent-state-be-an-event-log-or-a-mutable-object)
- [103: How do you manage a context window that is too small for the task?](#103-how-do-you-manage-a-context-window-that-is-too-small-for-the-task)
- [104: What should a compaction design guarantee?](#104-what-should-a-compaction-design-guarantee)
- [105: What is prompt injection in a coding agent, and how does it arise?](#105-what-is-prompt-injection-in-a-coding-agent-and-how-does-it-arise)
- [106: What are the main security risks of a coding agent?](#106-what-are-the-main-security-risks-of-a-coding-agent)
- [107: Why is a permission list alone not enough for command safety?](#107-why-is-a-permission-list-alone-not-enough-for-command-safety)
- [108: Is a git worktree a security boundary?](#108-is-a-git-worktree-a-security-boundary)
- [109: How would you design the backend of a cloud coding agent?](#109-how-would-you-design-the-backend-of-a-cloud-coding-agent)
- [110: How do you run many agents in parallel safely?](#110-how-do-you-run-many-agents-in-parallel-safely)
- [111: How do you handle merge conflicts between parallel agent branches?](#111-how-do-you-handle-merge-conflicts-between-parallel-agent-branches)
- [112: How do you keep a code index consistent while files change during a run?](#112-how-do-you-keep-a-code-index-consistent-while-files-change-during-a-run)
- [113: Why might an agent use tree-sitter instead of plain text chunks?](#113-why-might-an-agent-use-tree-sitter-instead-of-plain-text-chunks)
- [114: How does a repository map fit inside a token budget?](#114-how-does-a-repository-map-fit-inside-a-token-budget)
- [115: How do language servers (LSP) help a coding agent?](#115-how-do-language-servers-lsp-help-a-coding-agent)
- [116: How should a test selection step work during an agent loop?](#116-how-should-a-test-selection-step-work-during-an-agent-loop)
- [117: How do flaky tests affect a coding agent?](#117-how-do-flaky-tests-affect-a-coding-agent)
- [118: How do you evaluate an agent architecture with a harness?](#118-how-do-you-evaluate-an-agent-architecture-with-a-harness)
- [119: What should a trajectory log contain?](#119-what-should-a-trajectory-log-contain)
- [120: How do you measure whether an edit tool works well?](#120-how-do-you-measure-whether-an-edit-tool-works-well)
- [121: How should an agent read very large files?](#121-how-should-an-agent-read-very-large-files)
- [122: How should an agent treat lockfiles and generated files?](#122-how-should-an-agent-treat-lockfiles-and-generated-files)
- [123: How do you protect secrets in a coding agent?](#123-how-do-you-protect-secrets-in-a-coding-agent)
- [124: How do multi-agent patterns work in coding tools?](#124-how-do-multi-agent-patterns-work-in-coding-tools)
- [125: How should a subagent's context be isolated?](#125-how-should-a-subagents-context-be-isolated)
- [126: Why should tools be idempotent?](#126-why-should-tools-be-idempotent)
- [127: How should a shell tool handle cancellation?](#127-how-should-a-shell-tool-handle-cancellation)
- [128: How do you stream tool output to the user while the command runs?](#128-how-do-you-stream-tool-output-to-the-user-while-the-command-runs)
- [129: How do you persist and resume a session?](#129-how-do-you-persist-and-resume-a-session)
- [130: How can an agent checkpoint and undo its changes?](#130-how-can-an-agent-checkpoint-and-undo-its-changes)
- [131: What is the difference between a rollback and a git revert?](#131-what-is-the-difference-between-a-rollback-and-a-git-revert)
- [132: How do you design permission prompts so users do not approve everything?](#132-how-do-you-design-permission-prompts-so-users-do-not-approve-everything)
- [133: What network policy should a cloud coding agent use?](#133-what-network-policy-should-a-cloud-coding-agent-use)
- [134: What supply chain risks come from an agent installing packages?](#134-what-supply-chain-risks-come-from-an-agent-installing-packages)
- [135: How do you cache dependencies in a cloud agent?](#135-how-do-you-cache-dependencies-in-a-cloud-agent)
- [136: How can a team control the cost of many agent runs?](#136-how-can-a-team-control-the-cost-of-many-agent-runs)
- [137: How does latency change the design of an agent?](#137-how-does-latency-change-the-design-of-an-agent)
- [138: Why might a separate review agent be useful?](#138-why-might-a-separate-review-agent-be-useful)
- [139: How would you add an agent to a CI pipeline for code review?](#139-how-would-you-add-an-agent-to-a-ci-pipeline-for-code-review)
- [140: How do you observe a coding agent in production?](#140-how-do-you-observe-a-coding-agent-in-production)
- [141: What are the common failure modes of coding agents?](#141-what-are-the-common-failure-modes-of-coding-agents)
- [142: How should the definition of done be designed?](#142-how-should-the-definition-of-done-be-designed)
- [143: How do you stop an agent from weakening tests?](#143-how-do-you-stop-an-agent-from-weakening-tests)
- [144: Write a minimal agent loop in Node.js with tool dispatch.](#144-write-a-minimal-agent-loop-in-nodejs-with-tool-dispatch)
- [145: How would you compare Claude Code, Aider and OpenHands in architecture terms?](#145-how-would-you-compare-claude-code-aider-and-openhands-in-architecture-terms)
- [146: When is a local agent a better choice than a cloud agent?](#146-when-is-a-local-agent-a-better-choice-than-a-cloud-agent)
- [147: How would you design a PR bot that addresses review comments?](#147-how-would-you-design-a-pr-bot-that-addresses-review-comments)
- [148: The agent keeps editing the same file and failing the tests. How do you debug it?](#148-the-agent-keeps-editing-the-same-file-and-failing-the-tests-how-do-you-debug-it)
- [149: The agent deleted a migration file. How do you prevent that?](#149-the-agent-deleted-a-migration-file-how-do-you-prevent-that)
- [150: How do you decide which parts of a coding agent to build yourself and which to buy?](#150-how-do-you-decide-which-parts-of-a-coding-agent-to-build-yourself-and-which-to-buy)

---

# Easy Questions (1-50)

## 1: What is a coding agent?

A coding agent is a program that uses a language model to change code in a real project. The model can read files, edit them, run commands such as tests or a build, and look at the results. It repeats these steps until the task is done or it gets stuck. Claude Code, OpenAI Codex, Cursor agent mode, Aider, OpenHands and SWE-agent all work this way, though they differ in where they run and how much they ask the user.

## 2: How is a coding agent different from a code completion tool?

A completion tool suggests the next few tokens while you type, and it does not act on your files. A coding agent takes a task such as "add pagination to the users API", decides which files to open, makes the edits, runs the tests and reads the output. The unit of work is a task with many steps, not a single suggestion.

## 3: What is the agent loop?

The agent loop is the cycle that drives the agent. The program sends the conversation to the model, the model replies with either text or one or more tool calls, the program runs those tools, and the results are added to the conversation. Then the loop starts again. It stops when the model replies with text and no tool calls, or when a step limit or budget is reached.

## 4: What does the model see on each turn of the loop?

On each turn the model gets the full message list: the system prompt, the tool definitions, any project context file such as CLAUDE.md or AGENTS.md, the user task, earlier model replies, and the output of every earlier tool call. The model has no memory outside this input. If a file was read ten turns ago and is no longer in the list, the model cannot see it unless it reads it again.

## 5: What is a tool call?

A tool call is a structured request from the model to run a named function with arguments, for example `read_file` with a path. The model does not run the function itself. It writes the request, the agent program validates it and runs the function, and then it sends the result back as a tool result message. The model only sees what the program returns.

```js
// What the model sends (simplified)
{
  type: "tool_use",
  id: "toolu_01",
  name: "read_file",
  input: { path: "src/users.js", startLine: 1, endLine: 80 }
}
```

## 6: Which tools do most coding agents have?

Most coding agents have a small set of tools: read a file, write or edit a file, search the repository, run a shell command, and sometimes list a directory or fetch a web page. Some add a todo or plan tool and tools for subagents. Fewer tools usually means fewer mistakes, so a good agent keeps the set small and clear.

## 7: What is the difference between str_replace edits and whole-file writes?

A str_replace edit gives the old text and the new text, and the tool replaces the old text in the file. A whole-file write sends the full new file content. The str_replace style is cheaper for large files and makes it clear what changed. Whole-file writes are simpler for the model and are often used for new files or small files.

## 8: Why do coding agents prefer exact-match edits?

An exact-match edit fails if the old text is not found or appears more than once. That failure is useful: the model learns that its view of the file is wrong and reads the file again. A silent edit at a guessed line number can change the wrong code without any error. Most agents, including Claude Code's Edit tool, use this exact-string approach.

## 9: What is a unified diff, and why do some agents use it?

A unified diff is the standard patch format, with lines starting with a minus or plus sign and hunk headers that give line numbers. Aider has a udiff edit format based on it. Diffs use fewer tokens than whole files. The downside is that models often get line counts or context lines wrong, so the patch fails to apply. For that reason, some tools use search and replace blocks instead.

## 10: Why is rewriting a whole file expensive?

The model must output every line of the file, even the lines it did not change. That costs output tokens, which are slower and more expensive than input tokens. It also raises the chance that the model changes or drops a line by accident. For a 2,000 line file, a small fix written as a whole-file write is much more costly than a targeted edit.

## 11: What is grep and why do coding agents use it?

Grep searches file contents for a pattern and prints matching lines with file names and line numbers. Coding agents use it to find where a function is defined, where a config key is used, or which files import a module. It is fast, exact and easy for the model to understand, so it is the default search tool in many agents.

## 12: What is ripgrep?

Ripgrep (the `rg` command) is a fast search tool written in Rust. It respects `.gitignore` by default, skips hidden and binary files, and searches large repositories quickly. Many coding agents, including Claude Code, use ripgrep or a similar tool as their search backend.

## 13: What is a repository map?

A repository map is a short summary of the codebase that lists important files and the key symbols in them, such as functions and classes, with their signatures. Aider builds one and sends it to the model so the model can see the shape of the project without reading every file. It is usually limited to a token budget, so the most relevant parts are shown first.

## 14: What is an embeddings index in a coding agent?

An embeddings index splits code into chunks, turns each chunk into a vector with an embedding model, and stores the vectors. A search query is turned into a vector too, and the closest chunks are returned. Cursor uses an index like this for codebase-wide questions. It helps when the model does not know the exact name it is looking for.

## 15: What is a context window?

The context window is the maximum number of tokens the model can take in one request, covering the input and the output space. Everything the agent wants the model to see must fit inside it. Coding agents must choose what to load, truncate long tool output and compact old turns so the window does not overflow.

## 16: What is CLAUDE.md?

CLAUDE.md is a markdown file that Claude Code reads at the start of a session. It holds project facts the agent needs every time, such as build commands, test commands, folder layout and team conventions. Claude Code also loads CLAUDE.md files from parent folders and from the user's home folder. The file is advisory: the model reads it and usually follows it, but nothing forces it to.

## 17: What is AGENTS.md?

AGENTS.md is an open convention for a markdown file that gives coding agents instructions for a repository. OpenAI Codex reads AGENTS.md files, starting from the global Codex folder and then from the repository root down toward the current folder, with more specific files applied later. Many other tools read it too. A team may keep the main content in AGENTS.md and point CLAUDE.md at it.

## 18: How do CLAUDE.md and AGENTS.md differ?

Both are plain markdown instruction files for the agent. CLAUDE.md is read by Claude Code, and its loading rules are Claude Code rules. AGENTS.md is a shared name used by Codex and other tools, and it is loaded by walking folders in the way that tool defines. The content can be the same. The main difference is which agents read which file name, so teams often keep one source and link the other to it.

## 19: What is shell execution in a coding agent?

Shell execution is the ability to run commands in a terminal, such as `npm test`, `git status` or `grep`. The agent sends a command string, the program runs it in a shell, and the exit code and output go back to the model. It is what lets the agent test its own work. It is also the most risky tool, so agents limit it with permissions or a sandbox.

## 20: Why do coding agents run tests?

Tests give the agent a fast, objective signal about whether a change works. The model can read a failing assertion, change the code and run the test again. Without tests, the agent can only guess. Most tasks in a real project go better when the agent runs the relevant tests after each edit.

## 21: What is a sandbox in a coding agent?

A sandbox is a restricted environment in which commands run, so they cannot change the whole machine or read private data. It can be a container, a virtual machine, or an operating system feature that limits file writes and network access. Codex cloud runs tasks in isolated containers, and Codex on a local machine uses OS-level sandboxing. OpenHands runs its runtime in Docker.

## 22: What is a permission prompt?

A permission prompt is a question the agent shows the user before it runs a risky action, such as a shell command or a file write outside the project. The user can allow it once, allow it always, or deny it. Permission prompts are the human check in the loop. Too many prompts cause approval fatigue, where users click allow without reading.

## 23: What is a git worktree?

A git worktree is a second working folder for the same repository, with its own checked-out branch. It shares the same `.git` data. Coding agents use worktrees so that several tasks can work on different branches at the same time without changing each other's files. Claude Code and OpenAI Codex both support worktree-based runs.

```bash
git worktree add ../repo-fix-login -b fix/login
cd ../repo-fix-login
git worktree list
```

## 24: What is a subagent?

A subagent is a separate agent run started by a main agent to do one job, often with its own context window and its own tool set. The main agent gives it a task, the subagent does the work, and only its final summary returns to the main conversation. Claude Code uses subagents for tasks such as searching a large codebase without filling the main context.

## 25: What is compaction?

Compaction shortens a long conversation by replacing old turns with a summary, so the session can keep going inside the context window. Claude Code has a compact command and does it automatically when the context gets full. A good compaction keeps the task, the decisions made, the open problems and the file paths in use, and drops old tool output.

## 26: What is a background or cloud agent?

A background agent runs a task on remote infrastructure instead of on the user's laptop. The user starts it, closes the laptop, and gets a notification or a pull request later. OpenAI Codex cloud, Cursor background agents and GitHub Copilot coding agent all work this way. Each task usually runs in its own container with a copy of the repository.

## 27: What is a pull request workflow for a coding agent?

In a pull request workflow, the agent creates a branch, commits its changes and opens a pull request. Humans review it in the normal way, with CI running the checks. The agent can also respond to review comments by pushing more commits. This keeps humans in charge of what is merged, and it fits well with the existing review process.

## 28: What is Claude Code?

Claude Code is Anthropic's coding agent. It runs as a terminal program and also has IDE and desktop integrations. It has tools for reading, editing, searching, shell execution and web access, plus features such as CLAUDE.md, hooks, subagents, skills, slash commands, MCP servers and permission rules. It runs on the user's machine and asks before it runs risky commands, according to its permission settings.

## 29: What is OpenAI Codex?

OpenAI Codex is OpenAI's coding agent. It has a local command-line tool, an IDE extension and a cloud version that runs tasks in isolated containers. It reads AGENTS.md files, uses a sandbox with an approval policy for local runs, and can work in git worktrees. The cloud version runs each task on its own copy of the repository and can return a pull request.

## 30: What is Cursor?

Cursor is an editor built on a VS Code base with an AI agent mode in its chat panel. The agent can read and edit files across the project, run terminal commands and use search tools, including a codebase index. It uses rules files such as `.cursor/rules/*.mdc` to guide the agent. Cursor also offers background agents that run in the cloud.

## 31: What is GitHub Copilot coding agent?

GitHub Copilot coding agent is a cloud agent that takes a task from a GitHub issue or from Copilot Chat. It runs in a sandbox on GitHub Actions, with a firewall that limits network access, and it creates a branch and a draft pull request. A person must review and merge the pull request. It can also respond to comments on its pull request.

## 32: What is Aider?

Aider is an open-source terminal coding agent. It works with many language model providers and keeps a repository map to find relevant code. It edits files using one of several edit formats, and it commits each change to git by default. It supports an architect mode in which one model plans the change and another model writes the edits.

## 33: What is OpenHands?

OpenHands is an open-source platform for software agents. Its agent runs actions such as shell commands, file edits and browser use inside a sandboxed runtime, which is usually a Docker container. The events of each run are recorded in an event stream. It started as a project with a web interface and was later split into a reusable SDK.

## 34: What is SWE-agent?

SWE-agent is an open-source research agent from Princeton that solves GitHub issues in a repository. Its key idea is the agent-computer interface, a set of simple commands for viewing files, moving through them, searching and editing. The project showed that the design of these commands has a large effect on how well a language model can do software work.

## 35: What is a tool schema?

A tool schema describes a tool to the model: its name, what it does, and the JSON schema of its input. The model uses this description to decide when to call the tool and what arguments to send. A clear description and strict types reduce bad calls. The schema is usually sent with every model request.

```js
const readFileTool = {
  name: "read_file",
  description: "Read a text file from the project. Returns numbered lines.",
  input_schema: {
    type: "object",
    properties: {
      path: {
        type: "string",
        description: "Path relative to the project root",
      },
      startLine: { type: "integer", minimum: 1 },
    },
    required: ["path"],
  },
};
```

## 36: Why must an agent read a file before editing it?

An edit based on a remembered version of a file can fail or damage code that has changed. Many agents enforce this by refusing to edit a file that has not been read in the current session, or by checking that the file has not changed since the read. The rule keeps the model's view of the code in line with the real file.

## 37: Why should tool errors be sent back to the model?

The model can only fix a problem it can see. If an edit fails because the text was not found, the error message should say so, and the model can read the file again and retry. If the program hides the error, the model thinks the edit worked and continues with the wrong state. Clear, short error messages are an important part of the agent design.

## 38: What role does a linter play in agent feedback?

A linter or type checker gives fast feedback about syntax and simple mistakes. SWE-agent runs a linter when an edit is made and rejects edits that create syntax errors. Other agents run the project's linter or `tsc` after edits. This catches problems before the slower test suite runs.

## 39: What is a test feedback loop?

A test feedback loop is the pattern where the agent edits code, runs tests, reads the failures and edits again. It works best when the tests are fast, the output is short, and the failure message points to the cause. Agents often run only the affected tests during the loop and the full suite at the end.

## 40: What is the difference between ask mode and auto mode?

In ask mode, the agent asks the user before each file write or risky command. In auto mode, it runs most actions without asking, within limits set by the sandbox or the permission rules. Auto mode is faster but needs a sandbox or strong rules. Most tools let the user choose the mode per session.

## 41: What is plan mode?

Plan mode lets the agent read the code and write a plan without editing files. The user reviews the plan and then approves it, after which the agent makes the changes. Claude Code has a plan mode. It is useful for large or unclear tasks, because the user can correct the approach before any file changes.

## 42: What is a hook in Claude Code?

A hook is a command or script that Claude Code runs at a set point in its lifecycle, such as before a tool runs or after it finishes. A hook can block a tool call by exiting with a specific code. Hooks are deterministic, which makes them better than CLAUDE.md for rules that must always hold, such as blocking a dangerous command.

## 43: What is MCP in the context of coding agents?

The Model Context Protocol (MCP) is an open protocol that lets an agent use tools and data from external servers. An MCP server might expose a database, an issue tracker or a browser. Coding agents such as Claude Code, Cursor and Codex can load MCP servers. Some teams prefer CLI tools like `gh` when a CLI does the same job, because it costs fewer tokens.

## 44: What is a slash command?

A slash command is a shortcut typed in the agent's chat prompt, such as `/compact` or `/clear` in Claude Code. Some slash commands are built in, and teams can add their own as markdown files that hold a saved prompt. They make routine tasks repeatable.

## 45: What is a skill in Claude Code?

A skill is a folder with a SKILL.md file and optional scripts or references that the agent can load when a task matches its description. Skills let the agent get detailed procedures on demand, so they do not use context space until needed. The approach keeps the always-loaded CLAUDE.md small.

## 46: What does the agent do after it finishes a change?

A good agent runs the checks for the change, reads the results, and summarizes what it changed and what it could not verify. Many agents also show a diff, commit the work or open a pull request, depending on the setup. The final message should say which tests passed and which did not run.

## 47: What is a session and how does resume work?

A session is one conversation with an agent, including its messages, tool calls and results. Agents store sessions on disk, so the user can resume them later with a command such as `claude --resume` or `codex resume`. A resumed session restores the history, but the repository state may have changed in the meantime, so the agent should check the files again.

## 48: What is a token, and why does it matter for coding agents?

A token is a small piece of text, often a part of a word, that the model reads and writes. Costs and context limits are measured in tokens. Coding agents use many tokens because each turn resends the conversation, so long tool outputs and large files increase cost quickly. Keeping outputs short is a basic cost control.

## 49: What is the difference between a local agent and a cloud agent?

A local agent runs on the developer's machine, uses local files and tools, and waits for the user when it needs approval. A cloud agent runs in a remote container with a copy of the repository, works without the user online, and usually ends with a pull request. Local agents are easier to steer. Cloud agents scale to many tasks at once.

## 50: Why do coding agents need a sandbox if they ask for permission?

Permission prompts depend on the user reading and deciding correctly, and the model can be tricked by text in a file or a web page. A sandbox limits the damage even when a bad command is allowed. Good setups use both: a sandbox that restricts writes and network access, and a permission policy for actions outside the sandbox.

# Moderate Questions (51-100)

## 51: How does an agent loop decide when to stop?

The loop usually stops when the model returns a reply with no tool calls, which the program treats as the final answer. Agents also add hard limits, such as a maximum number of steps, a token budget or a time limit, so a confused model cannot loop forever. Some stop early when the same tool call repeats several times in a row.

## 52: How do you detect a repeated action in the loop?

Keep a short history of recent tool calls, with their names and arguments. If the same call with the same input appears three or more times in a row, stop the loop or send the model a message that says it is repeating itself. This catches cases where an edit keeps failing the same way.

```js
function isStuck(history, limit = 3) {
  if (history.length < limit) return false;
  const last = history.slice(-limit);
  const key = (c) => `${c.name}:${JSON.stringify(c.input)}`;
  return last.every((c) => key(c) === key(last[0]));
}
```

## 53: What should a str_replace tool do when old_string appears more than once?

It should refuse the edit and report the number of matches, so the model can add more surrounding lines to make the match unique. Replacing the first match silently is a common source of wrong edits. Some tools accept a flag to replace all matches, but this should be explicit.

## 54: Write a minimal str_replace edit tool in Node.js.

The tool reads the file, counts matches of the old text, and writes the file only when there is exactly one match. It uses a replacer function so that `$` characters in the new text are not treated as special patterns.

```js
import { readFile, writeFile } from "node:fs/promises";

export async function strReplace(filePath, oldText, newText) {
  const content = await readFile(filePath, "utf8");
  const matches = content.split(oldText).length - 1;

  if (matches === 0) {
    throw new Error(
      "old_string was not found. Read the file again and copy the text exactly.",
    );
  }
  if (matches > 1) {
    throw new Error(
      `old_string matches ${matches} places. Add more surrounding lines.`,
    );
  }

  await writeFile(
    filePath,
    content.replace(oldText, () => newText),
    "utf8",
  );
  return `Edited ${filePath}`;
}
```

## 55: How should an edit tool handle line endings and file encoding?

The tool should detect the file's line endings (LF or CRLF) and write the new text with the same ending, so the diff shows only the real change. It should also read and write with the file's encoding, usually UTF-8, and keep a byte order mark if one exists. Ignoring this makes every line appear changed in git.

## 56: How can an agent confirm that an edit applied as intended?

Read the changed region again, or compare the new file with the old content plus the intended change. Many agents show the diff to the user or run `git diff` and feed the result to the model. The model then notices unexpected changes, such as whitespace damage or a deleted import.

## 57: Why do some models do poorly with diff-based edit formats?

A diff needs exact line numbers and context lines, and the model must count lines correctly across a long file. Small mistakes make the patch fail to apply, and models differ in how often they make these errors. Aider lets the user pick a format per model, and it uses simpler formats such as whole-file or search and replace for models that struggle with diffs.

## 58: What is fuzzy matching in an edit tool?

Fuzzy matching lets an edit succeed when the old text differs only in whitespace or indentation, which models often get slightly wrong. Some tools try an exact match first and then a more tolerant match. It is helpful, but it can also edit the wrong place, so a tool should accept a fuzzy match only when it is unique and close to the intent.

## 59: When is grep better than an embeddings index?

Grep is better when the model knows the exact name of a symbol, error message or config key. It is exact, cheap, needs no index and never goes stale. An embeddings index is better for concept questions such as "where do we handle refund retries", where the words in the code may not match the words in the question. Many agents use both.

## 60: What are the trade-offs of an embeddings index?

An index needs setup, storage and a refresh process when files change. It can return near matches that are not relevant, and it may send code to an external embedding service, which raises a privacy question. It also cannot show exact matches as reliably as grep. Teams should check where the index is stored and what leaves the machine.

## 61: How does chunking work for a code index?

Chunking splits files into pieces that fit the embedding model. Simple tools cut every N lines, while better tools split on syntax boundaries such as functions and classes, often using tree-sitter to find them. Good chunks keep a function body together and include the file path in the stored metadata, so a search hit can be opened in the right place.

## 62: What is hybrid search in a coding agent?

Hybrid search combines a keyword or grep style match with vector search and then merges the rankings. The keyword side finds exact identifiers, and the vector side finds related code. Cursor's documentation describes combining semantic search with grep for codebase questions, which is a form of hybrid search.

## 63: How does Aider rank files for its repository map?

Aider builds a graph where files are linked by the symbols one file defines and another file references. It then ranks the graph with a method similar to PageRank, and it boosts files that are already in the chat or mentioned by the user. The top-ranked tags are then fitted into a token budget. The result is a short map of the most connected parts of the code.

## 64: How do you keep a code index up to date?

Watch the file system for changes and re-index only the changed files, identified by a content hash. Storing the hash of each file lets the agent skip files that have not changed since the last run. Without this, the index returns stale line numbers and the model edits the wrong code.

## 65: How do agents exclude files they should not read?

Agents respect `.gitignore` for search, and many also support their own ignore files such as `.cursorignore`. Claude Code can block reads with permission deny rules, for example for `.env` files. Excluding generated code, build output and secrets reduces noise and risk. Exclusion rules should be checked for every tool, because a rule that covers search may not cover a direct read.

## 66: How would you write a shell tool in Node.js with a timeout?

Use `child_process.spawn` with a shell, collect output up to a size limit, and kill the process when the timer ends. Return the exit code with the output, so the model knows whether the command worked. The timeout is needed because a command such as a dev server or a waiting prompt would otherwise block the loop.

```js
import { spawn } from "node:child_process";

export function runShell(
  command,
  { cwd, timeoutMs = 120_000, maxChars = 20_000 } = {},
) {
  return new Promise((resolve) => {
    const child = spawn("bash", ["-c", command], { cwd });
    let output = "";

    const collect = (chunk) => {
      if (output.length < maxChars) output += chunk.toString();
    };
    child.stdout.on("data", collect);
    child.stderr.on("data", collect);

    const timer = setTimeout(() => {
      child.kill("SIGKILL");
      output += `\n[killed after ${timeoutMs} ms]`;
    }, timeoutMs);

    child.on("close", (code) => {
      clearTimeout(timer);
      resolve(`exit ${code}\n${output.slice(0, maxChars)}`);
    });
  });
}
```

## 67: Should a shell tool keep one shell session or start a new one for each command?

Starting a new shell for each command is simpler and more predictable, because each run is isolated. A persistent shell keeps the current directory and environment variables between commands, which helps with multi-step work, but a stuck command can block the session. Many agents start fresh shells and pass the working directory explicitly, which avoids this state problem.

## 68: How should an agent handle long test output?

Test output can fill the context window quickly. The tool should keep the first and last lines, drop repeated lines, and report the count of failures. Many agents run test runners with quiet flags, or pipe the output through a summary step. Teams can also use a test-runner subagent that returns only the failures, so the main context stays clean.

## 69: What are the common sandbox options for a coding agent?

Options include a container (Docker or a cloud container), a virtual machine, and an OS-level sandbox. On macOS the sandbox may use Seatbelt profiles, and on Linux it may use bubblewrap or seccomp. Each option limits file writes, network access or process rights in a different way. The right choice depends on how much trust the team puts in the code the agent runs.

## 70: How do permission rules work in Claude Code?

Claude Code's settings file has `allow`, `ask` and `deny` lists of rules for tools, such as `Bash(npm test)` or `Read(./.env)`. Deny rules win over allow rules, so a team can block a dangerous pattern even if a user allows a broad rule. Rules are stored in project, user or local settings files, and teams often commit the project file for shared policy.

```json
{
  "permissions": {
    "allow": ["Bash(npm test)", "Bash(npm run lint)"],
    "ask": ["Bash(git push:*)"],
    "deny": ["Read(./.env)", "Bash(rm -rf:*)"]
  }
}
```

## 71: What do Codex sandbox and approval settings control?

Codex separates what the agent can touch from when it must stop and ask. The sandbox setting, such as read-only or workspace-write, limits file writes and network access. The approval policy decides when the agent must ask before it runs a command outside the sandbox. Local presets combine the two, and the cloud version runs tasks in its own isolated environment.

## 72: How do you limit risky commands in a tool that has no sandbox?

Use an allowlist of commands the agent may run without asking, and require approval for everything else. Add a hook or wrapper that blocks patterns such as recursive deletes and force pushes. Run the agent under a separate user account with no access to secrets. These controls are weaker than a real sandbox, so they suit trusted repositories.

## 73: Why do teams use subagents?

Subagents keep large side tasks out of the main context. A subagent can read dozens of files to answer one question and return a short summary. Subagents can also run in parallel on independent parts of a task. They add cost, because each one has its own context, so they fit tasks where the summary is much smaller than the raw reading.

## 74: How should a subagent return its result?

It should return a short, structured summary with the facts the main agent needs, such as file paths, line numbers and a clear answer. It should not return raw file contents unless they are needed. Some systems cap the size of the returned text. A clear output format helps the main agent act on the result without reading the subagent's whole transcript.

## 75: What does compaction usually keep and drop?

A good compaction keeps the user's goal, constraints, decisions made, files changed, open errors and next steps. It drops raw tool output that is no longer needed, such as old test logs and file listings. After compaction, the agent often re-reads the files it still needs, because the summary may not contain their exact text.

## 76: What belongs in a CLAUDE.md or AGENTS.md file?

Put facts the agent needs on every task: how to install, build, test and lint, the folder layout, naming rules, and things the agent must not do. Keep it short, because it is sent with every turn. Long reference docs should be linked or moved into skills, which load only when needed. Do not write rules the linter already enforces, since the model should not spend tokens on them.

## 77: Why is a hook better than a CLAUDE.md rule for some policies?

A CLAUDE.md rule is advice, and the model can ignore it when the task is hard or the context is long. A hook runs code every time, so a rule such as "never run `rm -rf /`" is enforced by the program. Hooks are the right place for rules that must always hold. CLAUDE.md is the right place for guidance and style.

```js
// .claude/hooks/block-dangerous.js
// Claude Code passes the event as JSON on stdin.
let input = "";
process.stdin.on("data", (chunk) => (input += chunk));
process.stdin.on("end", () => {
  const event = JSON.parse(input);
  const command = event.tool_input?.command ?? "";

  if (/\brm\s+-rf\s+\/(\s|$)/.test(command)) {
    console.error("Blocked: recursive delete of the root folder.");
    process.exit(2); // exit code 2 blocks the tool call
  }
  process.exit(0);
});
```

## 78: Why do agents use git worktrees for parallel tasks?

Each task gets its own folder and branch, so two agents can edit the same project without writing over each other's files or sharing a dirty index. The changes stay separate until each task is merged. The alternative, one branch and one folder, forces tasks to run one at a time or leads to mixed changes.

## 79: What should a team do about worktree cleanup?

Remove a worktree when its task ends, with `git worktree remove`, and then delete the branch if it is merged or no longer needed. Run `git worktree prune` to clear stale entries. Agents that create many worktrees can fill the disk, so cleanup should be part of the task's end state.

```bash
git worktree remove ../repo-fix-login
git branch -d fix/login
git worktree prune
```

## 80: How does a background agent report its progress?

It usually writes logs to a task page, shows its steps and commands, and posts a status when it finishes or gets blocked. The user can open the session, read the transcript and send more instructions. The final result is a branch, a pull request or a summary, and a notification tells the user it is ready.

## 81: How does a cloud agent get the repository and dependencies?

The service clones the repository at a chosen branch into a fresh container. A setup step installs dependencies, often with a cache, and the agent then works in that copy. Codex cloud separates a setup phase that can reach the network from an agent phase that may run offline by default. Copied state, such as local files that are not committed, is not available in the cloud task.

## 82: How does a coding agent use CI as feedback?

The agent opens the checks on its pull request, reads the failing job log with a CLI such as `gh run view --log-failed`, fixes the code and pushes again. This is useful because CI runs the full test suite in a clean environment. Teams should set a limit on how many CI retries the agent may make, so it does not spend money on a broken test.

```bash
gh pr checks 123
gh run view 456789 --log-failed | tail -n 80
```

## 83: What does GitHub Copilot coding agent limit by default?

Its network access runs through a firewall that allows a set of hosts needed by GitHub and a recommended list for downloading dependencies. Teams can add hosts to the allowlist. The agent cannot approve or merge its own pull request. Workflows on its pull request wait for a person with write access to approve them, and it does not get the repository's Actions secrets at runtime.

## 84: How do Cursor rules files work?

Cursor reads rules from `.cursor/rules/*.mdc` files. Each file has a YAML header that can set a description, a glob pattern for the files it applies to, and whether it is always on. The agent loads a rule when its glob matches the files in use, which keeps the context smaller than one large rules file. The older `.cursorrules` file still works.

## 85: What does Aider do with git commits?

Aider commits each set of changes it makes to the repository by default, with a message that describes the edit. This makes every change easy to review, undo or cherry-pick. Users can turn auto-commit off, and then they must commit or review the diff themselves.

## 86: What is Aider's architect mode?

Architect mode uses two model roles. One model, the architect, reads the request and describes how the change should be made. A second model, the editor, turns that description into exact file edits. The split lets a strong reasoning model plan while a cheaper or more precise model writes the edit text.

## 87: How does OpenHands run a task safely?

OpenHands runs the agent's actions, such as shell commands, code execution and browser use, in a runtime, usually a Docker container. The agent does not run commands on the host. The run is recorded as a series of actions and observations in an event stream, which makes it possible to replay and audit the work.

## 88: What is an event stream, and why does it help?

An event stream is an ordered log of everything that happened in a run, including actions, observations and messages. The agent builds its next prompt from the log, and a UI can show the same log live. Storing events makes runs replayable and debuggable, and it is easier to test than a state object that changes in place.

## 89: What is the agent-computer interface in SWE-agent?

It is the set of commands the agent uses to work with the computer, such as opening a file, scrolling, searching, and editing a range of lines. The SWE-agent paper argues that these commands should be designed for a language model, not for a human. For example, the file viewer shows a limited window of lines, and the editor returns clear feedback.

## 90: Why does SWE-agent show only part of a file at a time?

A large file would take up too much of the context window, and models lose track of long inputs. SWE-agent's file viewer shows a window of about 100 lines, and the agent scrolls or searches to move through the file. This keeps each turn small and makes edits easier to target by line range.

## 91: How does SWE-agent handle invalid edits?

Its edit command runs a linter on the result, and if the edit would create a syntax error, the edit is rejected and the error is shown to the agent. The file is not changed. This gives the model a clear signal to fix its edit, which is cheaper than finding the error later in a test run.

## 92: What is SWE-bench, and why do agent builders use it?

SWE-bench is a benchmark of real GitHub issues from open-source Python projects, with tests that check whether the fix works. Agent builders use it to compare designs and models with a common score. A benchmark score does not show how an agent performs on a private codebase, so teams should test with their own tasks as well.

## 93: How can a team lower the cost of a coding agent?

Use a cheaper model for search and summary subagents, and keep the expensive model for planning and hard edits. Keep tool outputs short, avoid loading large files whole, and compact long sessions. Start a fresh session for a new task, since old context is sent again on every turn.

## 94: What is prompt caching and why does it matter for agents?

Prompt caching lets the provider reuse the processed form of a prefix of the prompt when the start of the next request is the same. Agents benefit because the system prompt, tool definitions and project context stay the same across turns. Changing the start of the prompt, such as adding a timestamp at the top, breaks the cache and raises cost.

## 95: How should an agent truncate long tool output?

Keep the beginning and the end, mark the cut clearly, and say how many characters were removed. Put the most useful part of the output, such as the error message or the summary line, where it will not be cut. The model should know it can ask for the full output with a narrower command.

```js
export function truncate(text, max = 8000) {
  if (text.length <= max) return text;
  const head = text.slice(0, Math.floor(max * 0.7));
  const tail = text.slice(-Math.floor(max * 0.3));
  const removed = text.length - head.length - tail.length;
  return `${head}\n[... ${removed} characters removed ...]\n${tail}`;
}
```

## 96: How should an agent recover when an edit keeps failing?

Feed the exact error back, make the model read the current file, and limit the number of retries. If the same edit fails three times, the agent should stop, report what it tried and ask for help. Continuing to retry the same approach wastes tokens and often makes the code worse.

## 97: What is a todo or plan tool, and why do agents use one?

A todo tool lets the model write a list of steps and mark each one as done. The list stays in the context or in the UI, so the model keeps track of a long task after compaction. It also gives the user a clear view of progress. Claude Code and several other agents use task lists like this.

## 98: How do agents handle a change that touches many files?

They start with a search to find all call sites, make a plan, and edit the files in a sensible order, such as types first and then callers. They run the type checker or compiler after each batch, not only at the end. For a large rename, a script that uses the language tools is often safer than many manual edits.

## 99: How do you evaluate a coding agent on your own team?

Pick a set of real past tasks with known good results, run the agent on a copy of each, and check the tests and the diff. Measure pass rate, number of steps, cost and the amount of human review needed. Track failures by type, such as wrong file, failed edit or skipped test, because each type points to a different fix.

## 100: What is a good design principle for coding agent tools?

Keep each tool small and clear, make the output short and useful, and make errors explicit. Put the rules that must hold in code, not only in prompts. Let the model see the same state a human would see, and let it recover from mistakes without help. These principles matter more than the choice of model for most day-to-day results.

# Advanced Questions (101-150)

## 101: How would you design a coding agent from scratch?

Start with five parts: a model client, a tool registry, a loop that runs tool calls, a transcript store, and a policy layer for permissions. Add a context builder that loads project files and a compaction step. Put the shell and file tools inside a sandbox from the start, not as a later addition. Keep the loop itself small, because most of the quality comes from the tools, the context and the feedback.

## 102: Should the agent state be an event log or a mutable object?

An append-only event log is easier to replay, audit and resume. Each event records what the model asked for and what the tool returned. A mutable state object is simpler for small agents, but it loses history and makes bugs hard to trace. Most production agents keep a log of events and build a view of the current state from it.

## 103: How do you manage a context window that is too small for the task?

There are three main options: a sliding window that drops old turns, summarization or compaction, and offloading work to subagents that return short results. Good systems combine them. They keep the task and recent turns in full, summarize older work, and send research to subagents. They also store large results on disk and give the model a path to read in pieces.

## 104: What should a compaction design guarantee?

It should keep the goal, hard constraints, decisions with reasons, changed files, unresolved errors and the next step. It should not keep stale tool output. After compaction, the agent should re-read the files it will edit, because summaries can contain outdated code. Test the design by checking whether the agent continues correctly after compaction on a long task.

## 105: What is prompt injection in a coding agent, and how does it arise?

Prompt injection happens when text from an untrusted source, such as a README, a web page, an issue or a dependency's docs, tells the model to do something the user did not ask for. The text reaches the model through the tool results. A coding agent is at risk because it reads a lot of untrusted text and can run commands. Defenses include limiting network access, requiring approval for risky actions, and keeping secrets out of reach.

## 106: What are the main security risks of a coding agent?

The main risks are reading secrets from `.env` files or credential stores, sending code or secrets over the network, running destructive commands, installing malicious packages, and writing to files outside the project. A sandbox with no secrets mounted, restricted egress and a read-only default mount addresses most of them. The team still needs review, since the agent can write code with bugs or backdoors.

## 107: Why is a permission list alone not enough for command safety?

Command text is hard to classify. Commands can hide actions in shell syntax, scripts, aliases or arguments, so a pattern such as `npm test` can run anything a script contains. A permission list is useful for common safe cases, but a sandbox must enforce the real limits. Some tools add a classifier model that reviews a command before it runs, but that model can also be fooled, so it is a layer, not the boundary.

## 108: Is a git worktree a security boundary?

No. A worktree gives separate files and a separate branch, but it shares the same `.git` directory and its hooks and config. An agent that writes a git hook in one worktree can get that hook run as the user in another. Worktrees isolate work for correctness, not security. Use a container or a separate user account when isolation matters for safety.

## 109: How would you design the backend of a cloud coding agent?

Use a queue of tasks, a scheduler that starts one container per task from a prepared image, and a storage layer for the repository snapshot and the logs. The worker runs the agent loop, streams events to the user, and pushes a branch or opens a pull request at the end. Add quotas per user and per repository, timeouts for every task, and a cleanup job for finished containers.

## 110: How do you run many agents in parallel safely?

Give each agent its own worktree or container, limit how many run at once, and set a budget per task. Use rate limiting to stay within model provider limits. Plan the work so tasks touch different files where possible. Expect merge conflicts when tasks overlap, and have a process for rebasing or rejecting a task that conflicts with another one.

## 111: How do you handle merge conflicts between parallel agent branches?

Detect overlap early by comparing the files each task touches. Merge in a fixed order, and let the agent that wrote a branch resolve conflicts with its own changes, since it knows the intent. Run the tests after each merge, not only at the end. For many agents, a final integration task that reads all changes and fixes breakage is often cheaper than manual work.

## 112: How do you keep a code index consistent while files change during a run?

Record a content hash for each indexed file and compare it when a search hit is used. Index updates should be atomic: build the new chunks, then swap them in. A file watcher triggers re-indexing, and a read-time check catches stale results. Without these checks, the agent may edit code at a line number from an earlier version.

## 113: Why might an agent use tree-sitter instead of plain text chunks?

Tree-sitter parses code into a syntax tree for many languages, so the agent can find function and class boundaries exactly. This gives chunks that match real units of meaning and symbol lists for a repository map. Plain text chunks are simpler and work for any file type, so good tools use both: syntax-aware chunks for code and plain chunks for docs and config.

## 114: How does a repository map fit inside a token budget?

The tool ranks the symbols or files, then adds them one at a time until the budget is full. Aider uses a binary search over the number of ranked entries to find the largest map that fits the budget. The budget is usually a fraction of the context window, so the map does not crowd out the task.

## 115: How do language servers (LSP) help a coding agent?

An LSP server gives exact answers for definitions, references, types and diagnostics. An agent can ask for all callers of a function instead of relying on grep, which can match unrelated names. The diagnostics from the server are also a fast feedback signal after each edit. The cost is startup time and the need to keep the server in sync with the files.

## 116: How should a test selection step work during an agent loop?

Map changed files to the tests that cover them, using the import graph, test naming or a coverage report. Run that subset during the loop and the full suite in CI or at the end. Mark the result clearly, so the agent does not claim the full suite passed when only a subset ran. Test selection tools are useful, but a missed test can let a bug through.

## 117: How do flaky tests affect a coding agent?

A flaky test fails for reasons unrelated to the change, and the agent may try to fix code that is correct, or change the test to make it pass. The agent should re-run a failing test once, report flakiness, and avoid editing a test just to make it pass unless the test is wrong. Teams should quarantine flaky tests so agents get clear signals.

## 118: How do you evaluate an agent architecture with a harness?

Build a set of tasks with a starting repository, a hidden or public test, and a fixed time and step limit. Run each agent version on the set with the same model settings, and record the pass rate, steps, tokens and failures. Keep the harness deterministic where possible, and repeat runs, because model output varies. Compare changes to the agent against the same tasks before shipping them.

## 119: What should a trajectory log contain?

It should record each model request, the tool calls and results, timing, token counts, errors, the sandbox image version and the final diff. With this log, the team can replay a failed run, find the step where the agent went wrong and turn that case into a test. Logs need care, because they can contain secrets, so they should be redacted and access controlled.

## 120: How do you measure whether an edit tool works well?

Track the edit success rate, the number of retries per edit, and the number of edits that produce syntax or lint errors. Look at which failures are common, such as text not found, multiple matches or indentation problems. Use these numbers to tune the tool description and matching rules, and to pick the best edit format for each model.

## 121: How should an agent read very large files?

Read in ranges, search first to find the right lines, and show a window with line numbers. Avoid loading a whole generated file or a large log into the context. Tools that support offsets and limits let the model move through the file in steps. The model should always see the line numbers, because edits refer to them.

## 122: How should an agent treat lockfiles and generated files?

It should not edit lockfiles or generated code by hand, because the output would not match what the package manager or generator produces. The agent should run the install or generator command instead, and commit the result. Teams can mark these files as generated in git attributes and deny direct edits in the permission rules.

## 123: How do you protect secrets in a coding agent?

Keep secrets out of the sandbox where possible. Deny reads of `.env` and credential files, and inject only the secrets a task needs as environment variables. Redact known secret patterns from tool output before the model sees it or the log stores it. Rotate any secret that the agent printed, because the transcript may have been sent to a provider.

## 124: How do multi-agent patterns work in coding tools?

Common patterns are a planner that splits the task, workers that do parts of the job in parallel, and a reviewer that checks the diff. Another pattern is an orchestrator that starts subagents and merges their summaries. Each role should have its own tools and context, and the handoff should be a short, structured message. More agents add cost and coordination work, so the team should start with one agent and add roles only when a need is clear.

## 125: How should a subagent's context be isolated?

The subagent should get only the task description, the files it needs and the tools it is allowed to use. Its transcript stays in its own context, and the main agent receives only the final summary. Isolation keeps the main context clean and limits what a compromised subagent can reach, for example by giving a search subagent read-only tools.

## 126: Why should tools be idempotent?

The loop may retry a tool call after a timeout or a crash, so running the same call twice should not cause harm. A write tool should write the full intended content or check the current state before it changes anything. A command such as "create branch" should report that the branch exists instead of failing in a confusing way. Idempotent tools make retries safe.

## 127: How should a shell tool handle cancellation?

Use an `AbortSignal` so the user or the loop can cancel a run. When the signal fires, the tool should kill the whole process group, not only the shell, so child processes such as test workers also stop. Without this, a cancelled run can leave processes running and change files in the background.

```js
import { spawn } from "node:child_process";

export function runCancelable(command, { cwd, signal }) {
  return new Promise((resolve) => {
    const child = spawn("bash", ["-c", command], { cwd, detached: true });
    let output = "";
    child.stdout.on("data", (d) => (output += d));
    child.stderr.on("data", (d) => (output += d));

    const onAbort = () => process.kill(-child.pid, "SIGKILL");
    signal.addEventListener("abort", onAbort, { once: true });

    child.on("close", (code) => {
      signal.removeEventListener("abort", onAbort);
      resolve(`exit ${code ?? "killed"}\n${output}`);
    });
  });
}
```

Note that `detached: true` puts the child in its own process group on Unix, which is what makes the negative PID kill work.

## 128: How do you stream tool output to the user while the command runs?

Send each chunk from the process to the UI as an event, and keep the full output in the log. The model should still get the truncated final result, because the streamed chunks are for people. Streaming makes long builds feel responsive and lets the user stop a run that goes wrong early.

## 129: How do you persist and resume a session?

Write each event to an append-only file, such as JSON lines, as it happens. On resume, replay the events to rebuild the messages, check the repository state against what the log recorded, and warn if files changed. Store the session ID and the working directory so the agent can restore the right context.

## 130: How can an agent checkpoint and undo its changes?

Use git commits or stashes for each step, or a shadow repository that tracks snapshots of the working tree without touching the user's git history. A checkpoint before each edit lets the user roll back a single change. The shadow approach avoids cluttering the user's branch with agent commits.

## 131: What is the difference between a rollback and a git revert?

A rollback restores files to a checkpoint from earlier in the session, including files the agent wrote but did not commit. A git revert creates a new commit that undoes a committed change, and it leaves history in place. Agents should use checkpoints for in-progress work and reverts for work that is already committed or pushed.

## 132: How do you design permission prompts so users do not approve everything?

Ask only for actions that matter, group similar requests, and show the exact command or diff. Offer a narrow "allow this pattern" option rather than a broad "allow all". Remember decisions per project. Teams that see many prompts should tune the allow list, since approval fatigue makes the prompt useless.

## 133: What network policy should a cloud coding agent use?

Allow the package registries and code hosts the project needs, and deny everything else by default. Separate the setup phase, which may need the network to install dependencies, from the agent phase, which can run offline. Block access to cloud metadata endpoints and internal networks. Log blocked requests so the team can add hosts when needed.

## 134: What supply chain risks come from an agent installing packages?

The agent may pick a package name that looks right but is malicious, add a new dependency that the team did not approve, or run install scripts that execute code. Defenses include lockfile checks, a dependency allowlist, install with scripts disabled where possible, and review of any new dependency in the diff. Dependency changes should stand out in the pull request.

## 135: How do you cache dependencies in a cloud agent?

Build a base image with the common tools, and save a cache of the package store keyed by the lockfile hash. Each task then starts from the cache instead of downloading everything. Keep the cache read-only for the agent, so a bad task cannot poison it for other tasks.

## 136: How can a team control the cost of many agent runs?

Set a budget per task in tokens and time, count model calls and tool calls, and stop the run when the budget is spent. Track cost per repository and per user. Use prompt caching, cheaper models for simple steps, and short tool output. Review the cost of failed runs, because they often cost more than successful ones.

## 137: How does latency change the design of an agent?

Each model call adds seconds, so the number of turns matters more than any single tool call. Agents reduce turns by running independent tool calls in parallel, reading several files in one request and searching with one well-chosen pattern. A faster model for search and routine steps also helps, but turn count is usually the bigger factor.

## 138: Why might a separate review agent be useful?

The agent that wrote the change tends to defend its own choices and miss its own mistakes. A review agent reads only the diff, the task and the project rules, with fresh context and maybe a different model. It catches missing tests, broken contracts and style issues. The review still needs a human owner, because the review agent can also be wrong.

## 139: How would you add an agent to a CI pipeline for code review?

Trigger the job on pull request events, give it read access to the diff and the repository, and post comments through a token with limited scope. Pin the model and the prompt version so results are repeatable. Keep the job from pushing code or merging, and set a timeout and a cost cap. Store the output so reviewers can see what the agent checked.

## 140: How do you observe a coding agent in production?

Emit a trace span for each model call and each tool call, with attributes such as tool name, duration, exit code and token count. Use OpenTelemetry or a similar tool so the data goes to a standard backend. Dashboards should show success rate, average steps, cost and the most common errors. Traces are what make it possible to answer why a run failed.

## 141: What are the common failure modes of coding agents?

The usual failures are looping on the same action, stopping early with a claim that the work is done, editing the wrong file, calling APIs that do not exist, running a destructive command, and weakening tests to make them pass. Each needs a control: loop detection, a definition of done that includes tests, a read-before-edit rule, a type checker, permission rules and a check that the test files were not changed.

## 142: How should the definition of done be designed?

It should be a set of checks the agent cannot argue with: the named tests pass, the type checker and linter pass, the diff contains only the intended files, and no test was deleted or skipped. The agent should report which checks ran and which did not. A vague goal such as "fix the bug" leads to a claim of success without proof.

## 143: How do you stop an agent from weakening tests?

Check the diff for changes to test files, skipped tests, removed assertions and changed expected values. Ask for approval before changing a test that was not part of the task. A CI rule can flag test edits in an agent pull request. The rule for the agent should be to fix the code, and to explain any test change clearly if one is truly needed.

## 144: Write a minimal agent loop in Node.js with tool dispatch.

The loop takes a model call function, a map of tools and a message list. It sends the messages, runs each requested tool with errors caught and turned into results, and stops when the model sends no tool calls or the step limit is reached. The model adapter is passed in, so the loop does not depend on one provider.

```js
export async function runAgent({ callModel, tools, messages, maxSteps = 25 }) {
  const toolDefs = Object.values(tools).map((t) => ({
    name: t.name,
    description: t.description,
    input_schema: t.inputSchema,
  }));

  for (let step = 0; step < maxSteps; step++) {
    const reply = await callModel({ messages, tools: toolDefs });
    messages.push({ role: "assistant", content: reply.content });

    const calls = reply.content.filter((block) => block.type === "tool_use");
    if (calls.length === 0) return reply; // the model gave a final answer

    const results = [];
    for (const call of calls) {
      const tool = tools[call.name];
      let output;
      try {
        output = tool
          ? await tool.run(call.input)
          : `Unknown tool: ${call.name}`;
      } catch (err) {
        output = `Error: ${err.message}`;
      }
      results.push({
        type: "tool_result",
        tool_use_id: call.id,
        content: String(output),
      });
    }
    messages.push({ role: "user", content: results });
  }

  throw new Error(`Stopped after ${maxSteps} steps`);
}
```

## 145: How would you compare Claude Code, Aider and OpenHands in architecture terms?

Claude Code is a local, single-user agent with a tool loop, permission rules, hooks and subagents, and it runs on the user's machine with OS-level or container isolation available. Aider is a local terminal tool built around a repository map, edit formats and git commits, with the user driving each step. OpenHands is built around a sandboxed runtime and an event stream, and it is designed to run agents as a service. The main difference is where the agent runs and how the work is recorded.

## 146: When is a local agent a better choice than a cloud agent?

A local agent is better when the task needs the developer's environment, such as local databases, VPN access, a running dev server or a device. It is also easier to steer, because the user can see each step and interrupt it. A cloud agent is better for many independent, well-defined tasks where the work can happen while the user is away and the result is a pull request.

## 147: How would you design a PR bot that addresses review comments?

Trigger on new review comments, collect the comment thread and the diff, and run an agent that proposes a fix. Give it a fixed set of tools, a step limit and a rule to reply to each comment. Push the change to the same branch, and add a reply that says what changed. Guardrails include no merging, no changes outside the pull request's files, and a human resolution of disagreements.

## 148: The agent keeps editing the same file and failing the tests. How do you debug it?

Read the trajectory log and find the first step where the agent's view differed from the file. Check whether the edit tool returned a clear error, whether the file was re-read, and whether the test output was truncated in a way that hid the real error. Look for loop detection and for the stop rule. Fix the cause in the tool or the context first, then add a test case that reproduces the failure.

## 149: The agent deleted a migration file. How do you prevent that?

Deny delete and move operations on migration folders in the permission rules, and add a hook that blocks writes to them unless the task names the file. Protect the folder with CODEOWNERS and a required review in CI. Add a check in CI that fails when an existing migration is changed or removed. Explain the rule in the project context file, but rely on the hook and CI to enforce it.

## 150: How do you decide which parts of a coding agent to build yourself and which to buy?

Build the parts that carry your team's rules and data: the policy layer, the project context, the review checks and the evaluation harness. Buy or reuse the parts that are commodity and well tested, such as the sandbox runtime, the model client and the code search engine. Start with an existing agent, measure its failures on your own tasks, and build only the parts that fix those failures.
