# Gemini CLI Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about Gemini CLI, Google's open-source AI agent that runs in the terminal. The questions are split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers target the stable release line of Gemini CLI as of late 2026 (the v0.6x releases, last checked against the changelog from October 2026). The tool changes often, so check the official docs at geminicli.com for exact settings keys, command names and extension fields before you rely on them.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Gemini CLI?](#1-what-is-gemini-cli)
- [2: How do you install Gemini CLI?](#2-how-do-you-install-gemini-cli)
- [3: What do you need to run Gemini CLI on Node.js?](#3-what-do-you-need-to-run-gemini-cli-on-nodejs)
- [4: How do you start an interactive session?](#4-how-do-you-start-an-interactive-session)
- [5: How do you run Gemini CLI for one prompt and then exit?](#5-how-do-you-run-gemini-cli-for-one-prompt-and-then-exit)
- [6: What are the main ways to sign in to Gemini CLI?](#6-what-are-the-main-ways-to-sign-in-to-gemini-cli)
- [7: What is an API key used for in Gemini CLI?](#7-what-is-an-api-key-used-for-in-gemini-cli)
- [8: What is GEMINI.md?](#8-what-is-geminimd)
- [9: Where should you put the GEMINI.md file?](#9-where-should-you-put-the-geminimd-file)
- [10: What is the difference between a global and a project GEMINI.md file?](#10-what-is-the-difference-between-a-global-and-a-project-geminimd-file)
- [11: What is the /memory command used for?](#11-what-is-the-memory-command-used-for)
- [12: What is a slash command in Gemini CLI?](#12-what-is-a-slash-command-in-gemini-cli)
- [13: How do you get help inside a session?](#13-how-do-you-get-help-inside-a-session)
- [14: How do you clear the conversation in Gemini CLI?](#14-how-do-you-clear-the-conversation-in-gemini-cli)
- [15: How do you quit an interactive session?](#15-how-do-you-quit-an-interactive-session)
- [16: How do you reference a file in a prompt?](#16-how-do-you-reference-a-file-in-a-prompt)
- [17: What is the ! prefix used for?](#17-what-is-the--prefix-used-for)
- [18: What kinds of tools does Gemini CLI have built in?](#18-what-kinds-of-tools-does-gemini-cli-have-built-in)
- [19: What does the /tools command show?](#19-what-does-the-tools-command-show)
- [20: Does Gemini CLI ask before it changes a file?](#20-does-gemini-cli-ask-before-it-changes-a-file)
- [21: What is an approval mode?](#21-what-is-an-approval-mode)
- [22: What is the --yolo flag?](#22-what-is-the---yolo-flag)
- [23: What is plan mode?](#23-what-is-plan-mode)
- [24: How do you change the model Gemini CLI uses?](#24-how-do-you-change-the-model-gemini-cli-uses)
- [25: What model family does Gemini CLI use?](#25-what-model-family-does-gemini-cli-use)
- [26: What is a context window?](#26-what-is-a-context-window)
- [27: How do you save or resume a chat session?](#27-how-do-you-save-or-resume-a-chat-session)
- [28: What is the /compress command for?](#28-what-is-the-compress-command-for)
- [29: What is a checkpoint in Gemini CLI?](#29-what-is-a-checkpoint-in-gemini-cli)
- [30: Where is the settings file for Gemini CLI?](#30-where-is-the-settings-file-for-gemini-cli)
- [31: What kind of format are the settings files in?](#31-what-kind-of-format-are-the-settings-files-in)
- [32: What is an MCP server?](#32-what-is-an-mcp-server)
- [33: How do you list the MCP servers Gemini CLI is connected to?](#33-how-do-you-list-the-mcp-servers-gemini-cli-is-connected-to)
- [34: Where do you configure MCP servers?](#34-where-do-you-configure-mcp-servers)
- [35: What are extensions in Gemini CLI?](#35-what-are-extensions-in-gemini-cli)
- [36: How do you install an extension?](#36-how-do-you-install-an-extension)
- [37: What are custom commands?](#37-what-are-custom-commands)
- [38: How do you use a custom command with arguments?](#38-how-do-you-use-a-custom-command-with-arguments)
- [39: Is Gemini CLI free to use?](#39-is-gemini-cli-free-to-use)
- [40: What is the license of Gemini CLI?](#40-what-is-the-license-of-gemini-cli)
- [41: Does Gemini CLI run on Windows, macOS and Linux?](#41-does-gemini-cli-run-on-windows-macos-and-linux)
- [42: How do you update Gemini CLI?](#42-how-do-you-update-gemini-cli)
- [43: What are the release channels?](#43-what-are-the-release-channels)
- [44: What is the difference between Gemini CLI and the Gemini web app?](#44-what-is-the-difference-between-gemini-cli-and-the-gemini-web-app)
- [45: What is the difference between Gemini CLI and Gemini Code Assist?](#45-what-is-the-difference-between-gemini-cli-and-gemini-code-assist)
- [46: Can Gemini CLI work with Git?](#46-can-gemini-cli-work-with-git)
- [47: How do you give Gemini CLI a folder to work in?](#47-how-do-you-give-gemini-cli-a-folder-to-work-in)
- [48: What does the agent do when it runs a shell command?](#48-what-does-the-agent-do-when-it-runs-a-shell-command)
- [49: What is the best first thing to try with Gemini CLI?](#49-what-is-the-best-first-thing-to-try-with-gemini-cli)
- [50: Why do teams use Gemini CLI?](#50-why-do-teams-use-gemini-cli)

### Moderate Questions (51-100)

- [51: How does Gemini CLI decide which settings to use?](#51-how-does-gemini-cli-decide-which-settings-to-use)
- [52: What goes in a project .gemini/settings.json?](#52-what-goes-in-a-project-geminisettingsjson)
- [53: How do you add an MCP server to the settings file?](#53-how-do-you-add-an-mcp-server-to-the-settings-file)
- [54: Why should you avoid putting secrets straight into settings.json?](#54-why-should-you-avoid-putting-secrets-straight-into-settingsjson)
- [55: How do you limit which MCP tools the agent can call?](#55-how-do-you-limit-which-mcp-tools-the-agent-can-call)
- [56: What is the difference between a custom command and a GEMINI.md file?](#56-what-is-the-difference-between-a-custom-command-and-a-geminimd-file)
- [57: How would you write a custom command that runs a test suite and reports failures?](#57-how-would-you-write-a-custom-command-that-runs-a-test-suite-and-reports-failures)
- [58: What is a hook in Gemini CLI?](#58-what-is-a-hook-in-gemini-cli)
- [59: How do hooks in an extension get defined?](#59-how-do-hooks-in-an-extension-get-defined)
- [60: What is a subagent?](#60-what-is-a-subagent)
- [61: Why use a subagent instead of one long chat?](#61-why-use-a-subagent-instead-of-one-long-chat)
- [62: How does Gemini CLI handle a long-running task that might fail halfway?](#62-how-does-gemini-cli-handle-a-long-running-task-that-might-fail-halfway)
- [63: Where does Gemini CLI store checkpoints?](#63-where-does-gemini-cli-store-checkpoints)
- [64: What does sandboxing protect against?](#64-what-does-sandboxing-protect-against)
- [65: How do you turn on the sandbox for one run?](#65-how-do-you-turn-on-the-sandbox-for-one-run)
- [66: Why would you pick Docker or Podman for the sandbox?](#66-why-would-you-pick-docker-or-podman-for-the-sandbox)
- [67: What is the security.toolSandboxing setting?](#67-what-is-the-securitytoolsandboxing-setting)
- [68: How do you point Gemini CLI at a different context file name?](#68-how-do-you-point-gemini-cli-at-a-different-context-file-name)
- [69: How does the CLI find GEMINI.md files?](#69-how-does-the-cli-find-geminimd-files)
- [70: How do you check whether the agent loaded your GEMINI.md file?](#70-how-do-you-check-whether-the-agent-loaded-your-geminimd-file)
- [71: What is the --include-directories flag used for?](#71-what-is-the---include-directories-flag-used-for)
- [72: How do you run Gemini CLI in a CI job?](#72-how-do-you-run-gemini-cli-in-a-ci-job)
- [73: Why is non-interactive mode useful for scripts?](#73-why-is-non-interactive-mode-useful-for-scripts)
- [74: How do you get machine-readable output from Gemini CLI?](#74-how-do-you-get-machine-readable-output-from-gemini-cli)
- [75: What happens when you pipe text into Gemini CLI?](#75-what-happens-when-you-pipe-text-into-gemini-cli)
- [76: How do you reduce token use in a large repo?](#76-how-do-you-reduce-token-use-in-a-large-repo)
- [77: What is the role of .geminiignore?](#77-what-is-the-role-of-geminiignore)
- [78: How do you handle secrets in files the agent might read?](#78-how-do-you-handle-secrets-in-files-the-agent-might-read)
- [79: What is the difference between /chat and /compress?](#79-what-is-the-difference-between-chat-and-compress)
- [80: How do you run an agent on a remote machine with Gemini CLI?](#80-how-do-you-run-an-agent-on-a-remote-machine-with-gemini-cli)
- [81: What is the role of the GEMINI_API_KEY environment variable?](#81-what-is-the-role-of-the-gemini_api_key-environment-variable)
- [82: How would you set up Gemini CLI for a team with Vertex AI?](#82-how-would-you-set-up-gemini-cli-for-a-team-with-vertex-ai)
- [83: How do you control cost with Gemini CLI?](#83-how-do-you-control-cost-with-gemini-cli)
- [84: What is the /stats command for?](#84-what-is-the-stats-command-for)
- [85: How do you find which tools the agent used in a session?](#85-how-do-you-find-which-tools-the-agent-used-in-a-session)
- [86: How do you disable a built-in tool?](#86-how-do-you-disable-a-built-in-tool)
- [87: What is a policy file in Gemini CLI?](#87-what-is-a-policy-file-in-gemini-cli)
- [88: How would you stop the agent from editing a particular folder?](#88-how-would-you-stop-the-agent-from-editing-a-particular-folder)
- [89: What is an approval prompt, and how do you respond to one?](#89-what-is-an-approval-prompt-and-how-do-you-respond-to-one)
- [90: How do you tell the agent to follow a specific coding style?](#90-how-do-you-tell-the-agent-to-follow-a-specific-coding-style)
- [91: What is the best way to test a change that the agent made?](#91-what-is-the-best-way-to-test-a-change-that-the-agent-made)
- [92: Why should you review agent-made commits?](#92-why-should-you-review-agent-made-commits)
- [93: How do you resume the last session in Gemini CLI?](#93-how-do-you-resume-the-last-session-in-gemini-cli)
- [94: What is a common reason the agent loses track of a task?](#94-what-is-a-common-reason-the-agent-loses-track-of-a-task)
- [95: How do you write a good prompt for a code change?](#95-how-do-you-write-a-good-prompt-for-a-code-change)
- [96: How do you ask Gemini CLI to explain unfamiliar code?](#96-how-do-you-ask-gemini-cli-to-explain-unfamiliar-code)
- [97: What is the difference between the agent's plan and its actions?](#97-what-is-the-difference-between-the-agents-plan-and-its-actions)
- [98: How do you handle a bad result from the agent?](#98-how-do-you-handle-a-bad-result-from-the-agent)
- [99: What is a good way to share a workflow with the team?](#99-what-is-a-good-way-to-share-a-workflow-with-the-team)
- [100: What are the trade-offs of using an extension versus a project-level setting?](#100-what-are-the-trade-offs-of-using-an-extension-versus-a-project-level-setting)

### Advanced Questions (101-150)

- [101: How is Gemini CLI structured internally?](#101-how-is-gemini-cli-structured-internally)
- [102: What happens in one turn of the agent loop?](#102-what-happens-in-one-turn-of-the-agent-loop)
- [103: How does the CLI decide when a tool call needs approval?](#103-how-does-the-cli-decide-when-a-tool-call-needs-approval)
- [104: How do MCP tools differ from built-in tools in the loop?](#104-how-do-mcp-tools-differ-from-built-in-tools-in-the-loop)
- [105: What transports can an MCP server use with Gemini CLI?](#105-what-transports-can-an-mcp-server-use-with-gemini-cli)
- [106: How does the CLI keep long context under control?](#106-how-does-the-cli-keep-long-context-under-control)
- [107: How do you design a GEMINI.md file for a monorepo?](#107-how-do-you-design-a-geminimd-file-for-a-monorepo)
- [108: How do extension settings get merged with user and project settings?](#108-how-do-extension-settings-get-merged-with-user-and-project-settings)
- [109: How do you publish an extension for other people?](#109-how-do-you-publish-an-extension-for-other-people)
- [110: What does the extension manifest control?](#110-what-does-the-extension-manifest-control)
- [111: How would you secure a third-party extension?](#111-how-would-you-secure-a-third-party-extension)
- [112: What is prompt injection and why does it matter for Gemini CLI?](#112-what-is-prompt-injection-and-why-does-it-matter-for-gemini-cli)
- [113: How do you limit the damage from a prompt injection?](#113-how-do-you-limit-the-damage-from-a-prompt-injection)
- [114: How does Gemini CLI handle authentication for MCP servers?](#114-how-does-gemini-cli-handle-authentication-for-mcp-servers)
- [115: What is the risk of an MCP server that can write data?](#115-what-is-the-risk-of-an-mcp-server-that-can-write-data)
- [116: How would you audit what the agent did in a session?](#116-how-would-you-audit-what-the-agent-did-in-a-session)
- [117: How do you handle rate limits and quota errors in a long job?](#117-how-do-you-handle-rate-limits-and-quota-errors-in-a-long-job)
- [118: How would you compare two model choices for a task?](#118-how-would-you-compare-two-model-choices-for-a-task)
- [119: How does checkpointing interact with Git?](#119-how-does-checkpointing-interact-with-git)
- [120: What are the limits of checkpointing?](#120-what-are-the-limits-of-checkpointing)
- [121: How do you run the agent in an isolated environment for a risky task?](#121-how-do-you-run-the-agent-in-an-isolated-environment-for-a-risky-task)
- [122: What are the trade-offs of the macOS Seatbelt sandbox?](#122-what-are-the-trade-offs-of-the-macos-seatbelt-sandbox)
- [123: Why might gVisor be used as a sandbox runtime?](#123-why-might-gvisor-be-used-as-a-sandbox-runtime)
- [124: How do you pick a sandbox for a shared CI runner?](#124-how-do-you-pick-a-sandbox-for-a-shared-ci-runner)
- [125: What is the difference between the sandbox and the approval modes?](#125-what-is-the-difference-between-the-sandbox-and-the-approval-modes)
- [126: How do you enforce settings across a whole company?](#126-how-do-you-enforce-settings-across-a-whole-company)
- [127: How do you test a custom command before sharing it?](#127-how-do-you-test-a-custom-command-before-sharing-it)
- [128: How would you debug a hook that does not run?](#128-how-would-you-debug-a-hook-that-does-not-run)
- [129: What are the risks of a hook that runs on every tool call?](#129-what-are-the-risks-of-a-hook-that-runs-on-every-tool-call)
- [130: How do you use hooks for a policy check?](#130-how-do-you-use-hooks-for-a-policy-check)
- [131: What is the best way to version GEMINI.md changes?](#131-what-is-the-best-way-to-version-geminimd-changes)
- [132: How do you measure whether a GEMINI.md rule helps?](#132-how-do-you-measure-whether-a-geminimd-rule-helps)
- [133: How do you handle conflicting instructions between GEMINI.md files?](#133-how-do-you-handle-conflicting-instructions-between-geminimd-files)
- [134: How would you design a multi-step workflow with Gemini CLI?](#134-how-would-you-design-a-multi-step-workflow-with-gemini-cli)
- [135: How do you keep an agent from drifting during a long refactor?](#135-how-do-you-keep-an-agent-from-drifting-during-a-long-refactor)
- [136: What is the role of tests in agent-driven development?](#136-what-is-the-role-of-tests-in-agent-driven-development)
- [137: How do you handle the agent making the same mistake repeatedly?](#137-how-do-you-handle-the-agent-making-the-same-mistake-repeatedly)
- [138: What causes a session to become slow or expensive?](#138-what-causes-a-session-to-become-slow-or-expensive)
- [139: How would you migrate a team from another AI coding agent to Gemini CLI?](#139-how-would-you-migrate-a-team-from-another-ai-coding-agent-to-gemini-cli)
- [140: What are the main security questions to ask before adopting Gemini CLI?](#140-what-are-the-main-security-questions-to-ask-before-adopting-gemini-cli)
- [141: How do you keep Gemini CLI up to date across a team?](#141-how-do-you-keep-gemini-cli-up-to-date-across-a-team)
- [142: How would you use the CLI in a code review workflow?](#142-how-would-you-use-the-cli-in-a-code-review-workflow)
- [143: Why must the human stay in the loop for agent-made changes?](#143-why-must-the-human-stay-in-the-loop-for-agent-made-changes)
- [144: How do you handle a sandbox that breaks a tool the agent needs?](#144-how-do-you-handle-a-sandbox-that-breaks-a-tool-the-agent-needs)
- [145: How would you design an agent workflow that touches a database?](#145-how-would-you-design-an-agent-workflow-that-touches-a-database)
- [146: What metrics would you track for a team using Gemini CLI?](#146-what-metrics-would-you-track-for-a-team-using-gemini-cli)
- [147: How do you decide when not to use Gemini CLI?](#147-how-do-you-decide-when-not-to-use-gemini-cli)
- [148: A teammate reports that the agent deleted a folder. What do you do?](#148-a-teammate-reports-that-the-agent-deleted-a-folder-what-do-you-do)
- [149: How would you explain Gemini CLI's security model to a non-engineer?](#149-how-would-you-explain-gemini-clis-security-model-to-a-non-engineer)
- [150: How do you decide between Gemini CLI, another terminal agent and an IDE assistant?](#150-how-do-you-decide-between-gemini-cli-another-terminal-agent-and-an-ide-assistant)

---

# Easy Questions (1-50)

## 1: What is Gemini CLI?

Gemini CLI is an open-source AI agent from Google that runs in your terminal. You give it a prompt in natural language, and it can read and edit files, run shell commands, search the web and call external tools, all from the command line. It is powered by Gemini models and is released under the Apache 2.0 license.

## 2: How do you install Gemini CLI?

The usual way is to install the npm package globally, which needs Node.js installed on your machine:

```bash
npm install -g @google/gemini-cli
```

You can also run it once without installing it, with `npx @google/gemini-cli`. Then start it by typing `gemini` in a project folder.

## 3: What do you need to run Gemini CLI on Node.js?

You need a recent Node.js version (the official docs ask for Node.js 20 or newer) and a terminal. You also need a way to sign in, such as a personal Google account or an API key.

## 4: How do you start an interactive session?

Open a terminal in your project folder and run `gemini`. The CLI opens a chat-style prompt where you type requests. It keeps the conversation going until you quit the session.

## 5: How do you run Gemini CLI for one prompt and then exit?

Use the `-p` (or `--prompt`) flag with your question in quotes:

```bash
gemini -p "Summarize the files in the src folder"
```

This is useful in scripts and in CI jobs because the process prints the answer and exits.

## 6: What are the main ways to sign in to Gemini CLI?

The most common options are signing in with a personal Google account (the first run opens a browser login), setting a Gemini API key in the `GEMINI_API_KEY` environment variable, or using Vertex AI or a Google Cloud account for enterprise use. The right choice depends on your quota, billing and data rules.

## 7: What is an API key used for in Gemini CLI?

An API key lets the CLI call Gemini models with a key from Google AI Studio instead of a browser sign-in. It is common on servers and in automated jobs. Keep the key in an environment variable or a secret store and never commit it to a repo.

## 8: What is GEMINI.md?

GEMINI.md is a plain Markdown file that holds instructions and context for the agent. The CLI reads it at startup, so you can write project rules, coding style, folder layout and commands the agent should use. It works in a similar way to the CLAUDE.md file in Claude Code and the AGENTS.md file used by other tools.

## 9: Where should you put the GEMINI.md file?

Put it in the root of your project so the whole team shares it. You can also put one in a subfolder for module-specific rules. A global file in your home `.gemini` folder applies to every project on your machine.

## 10: What is the difference between a global and a project GEMINI.md file?

A global file sets personal preferences that apply everywhere, such as how you like answers formatted. A project file holds rules for one repo, such as the test command or the naming rules. Project context is usually more useful because it can be committed and shared.

## 11: What is the /memory command used for?

The `/memory` command lets you view, add and refresh the context loaded from GEMINI.md files during a session. It helps you check what the agent currently knows before you ask it to do work.

## 12: What is a slash command in Gemini CLI?

A slash command is a command you type in the interactive prompt, starting with a forward slash, such as `/help`, `/clear` or `/mcp`. These commands control the CLI itself, for example showing help, clearing the chat or listing MCP servers. Slash commands are different from shell commands, which the agent runs on your machine.

## 13: How do you get help inside a session?

Type `/help` in the interactive prompt to see the list of commands and shortcuts. You can also run `gemini --help` in the shell to see the command line flags.

## 14: How do you clear the conversation in Gemini CLI?

Use the `/clear` slash command. It clears the visible chat history so the agent starts with a fresh conversation. Your GEMINI.md context is still loaded after a clear.

## 15: How do you quit an interactive session?

Type `/quit` or `/exit` in the prompt. You can also press Ctrl+C twice, as the CLI asks before it closes.

## 16: How do you reference a file in a prompt?

Type `@` followed by a file or folder path, such as `@src/app.js`. The CLI adds that file's content to the prompt, so the model sees it. Tab completion helps you find paths.

## 17: What is the ! prefix used for?

Typing `!` at the start of a line puts the CLI in shell mode, so the text after it runs as a shell command on your machine. For example, `!git status` runs git status and shows the output. Shell commands you run this way are separate from the commands the agent proposes itself.

## 18: What kinds of tools does Gemini CLI have built in?

Gemini CLI comes with built-in tools that the model can call. They include tools to read files, write files, list folders, search file contents, edit text with replacements, run shell commands, fetch web pages and run a Google web search. The exact list can change between versions, so check `/tools` in the session to see what is active.

## 19: What does the /tools command show?

The `/tools` command lists the tools available to the agent in the current session. This includes the built-in tools and any tools that come from MCP servers or extensions.

## 20: Does Gemini CLI ask before it changes a file?

Yes. By default, actions that change files or run shell commands need your approval. The CLI shows a preview, such as a diff for an edit, and you can approve or reject it. You can relax this with approval modes, but the default is the safer choice.

## 21: What is an approval mode?

An approval mode controls how much the agent can do without asking you. The default mode asks for each risky action. Other modes let edits or tool calls run automatically. A flag such as `--yolo` approves all actions, which should only be used in a safe sandbox or on a trusted task.

## 22: What is the --yolo flag?

The `--yolo` flag (also `-y`) tells the CLI to approve all tool calls without asking. It is handy for trusted scripts, but it lets the agent run shell commands and change files with no check, so use it with care.

## 23: What is plan mode?

Plan mode is a read-only mode where the agent studies the code and writes a plan without changing any files. You switch to it when you want the agent to think first. After you approve the plan, the agent can carry it out. It is a good way to avoid surprises on large changes.

## 24: How do you change the model Gemini CLI uses?

Use the `--model` (or `-m`) flag when you start the CLI, such as `gemini -m` followed by a model name. You can also set a default model in the settings file. Model names change over time, so check the docs for names that are currently available.

## 25: What model family does Gemini CLI use?

Gemini CLI uses Gemini models from Google. The default is a Pro-class model with a large context window, and the CLI can fall back to a faster Flash-class model when you hit usage limits. The exact defaults depend on your sign-in method and the release you run.

## 26: What is a context window?

A context window is the amount of text, code and tool output the model can consider at one time. Gemini models have very large windows, so the CLI can read many files in one session. Even so, a long session fills the window, so you should keep prompts and file references focused.

## 27: How do you save or resume a chat session?

The CLI can save a chat with a `/chat` command and load it again later. This is useful when you want to pick up a task on another day. Check `/help` for the exact subcommands in your version.

## 28: What is the /compress command for?

The `/compress` command summarizes the conversation so far to free up context space. The agent keeps the key facts and drops the long raw history. It helps when a long session starts to slow down or lose track of details.

## 29: What is a checkpoint in Gemini CLI?

A checkpoint is a saved snapshot of your project taken before the agent changes files. If the result is not what you wanted, you can roll back to that snapshot. Checkpointing is off by default and is turned on in the settings file.

## 30: Where is the settings file for Gemini CLI?

The user settings file is `~/.gemini/settings.json` in your home folder. A project can add `.gemini/settings.json` in its own folder. Project settings override the user settings, and the user settings override the system defaults.

## 31: What kind of format are the settings files in?

Both settings files are JSON. You can edit them by hand, and many options can also be set with flags or environment variables. Keep the file valid JSON, because a syntax error can stop settings from loading.

## 32: What is an MCP server?

MCP stands for Model Context Protocol. An MCP server exposes tools, prompts or data to an AI client in a standard way. Gemini CLI can connect to MCP servers, which adds their tools to the agent so it can use things like issue trackers, databases or browsers.

## 33: How do you list the MCP servers Gemini CLI is connected to?

Use the `/mcp` slash command in the interactive session. It shows each configured server, its status and the tools it provides.

## 34: Where do you configure MCP servers?

MCP servers are set up in the `mcpServers` section of a settings file. Each entry gives a name and either a command to start the server, or a URL for a remote server. Project settings can add servers for one repo.

## 35: What are extensions in Gemini CLI?

Extensions are packages that bundle extra features for the CLI. An extension can include prompts, MCP servers, custom commands and hooks, all in one installable unit. Extensions are the main way to share a set of features across a team.

## 36: How do you install an extension?

Use the `gemini extensions` command with an install source, such as a Git repo or a local folder. Then check `/extensions` in the session to see what is loaded. Only install extensions from sources you trust, because they can add tools and run commands.

## 37: What are custom commands?

Custom commands are reusable prompts you save as TOML files in a `commands` folder. A file named `deploy.toml` becomes a command you can call as a slash command, and the file holds the prompt text. This saves you from typing the same long instructions again.

## 38: How do you use a custom command with arguments?

The TOML file holds a prompt template, and the CLI passes whatever you type after the command name into the template. Check the custom commands page in the docs for the placeholder syntax in your version.

## 39: Is Gemini CLI free to use?

A personal Google account gets a free usage tier with daily limits on requests. Paid API keys and Google Cloud accounts use billing based on tokens. The limits and prices change, so check the current pricing page before you plan a team rollout.

## 40: What is the license of Gemini CLI?

Gemini CLI is open source under the Apache 2.0 license. The source code is on GitHub in the google-gemini organization, so you can read it, file issues and send pull requests.

## 41: Does Gemini CLI run on Windows, macOS and Linux?

Yes. The npm package runs on macOS, Linux and Windows, as long as Node.js is installed. Some features, like certain sandbox options, depend on the operating system.

## 42: How do you update Gemini CLI?

If you installed it with npm, run `npm install -g @google/gemini-cli@latest` to get the newest stable build. The docs also describe preview and nightly channels for people who want newer features before they are stable.

## 43: What are the release channels?

Gemini CLI has three channels. The stable channel is the default and the safest for daily work. The preview channel has features that are almost ready. The nightly channel is built every day and can have bugs. Pick stable unless you need a feature from a newer channel.

## 44: What is the difference between Gemini CLI and the Gemini web app?

The web app is a chat interface in the browser. Gemini CLI runs in your terminal and works with your local files, shell and Git repo. It can change code on your machine, so it fits developer work better than general chat.

## 45: What is the difference between Gemini CLI and Gemini Code Assist?

Gemini CLI is a terminal agent you run yourself. Gemini Code Assist is a family of Google tools that adds AI help inside IDEs and on GitHub. They share models and some ideas, but they are separate products with their own setup.

## 46: Can Gemini CLI work with Git?

Yes. The agent can run Git commands through the shell tool, so it can check status, view diffs, create branches and make commits. Review every commit it makes, because the agent can write messages and changes you did not expect.

## 47: How do you give Gemini CLI a folder to work in?

Start the CLI from inside the folder you want it to use, because the current folder is the working context. The CLI reads files from there and in subfolders. You can also add other folders to the context from inside a session with a command in the docs.

## 48: What does the agent do when it runs a shell command?

The agent sends the command to your shell, waits for the output and reads it. Because this runs on your machine, you should check the command before you approve it. Long output can be trimmed or saved to a file for the model to read.

## 49: What is the best first thing to try with Gemini CLI?

Start in a small Git repo and ask it to explain the project structure, then ask for a small change such as adding a unit test. Watch what it reads and what it asks to run. This builds trust before you use it on larger tasks.

## 50: Why do teams use Gemini CLI?

Teams use it to speed up routine work such as reading unfamiliar code, writing tests, fixing small bugs, writing docs and running repetitive tasks. Shared GEMINI.md files, custom commands and extensions help keep the agent's behavior the same for everyone on the team.

# Moderate Questions (51-100)

## 51: How does Gemini CLI decide which settings to use?

It reads settings from several layers and merges them. The system defaults are the base, then the user file at `~/.gemini/settings.json`, then the project file at `.gemini/settings.json`. Settings in a closer layer override the ones further out, and command line flags override the files for that one run.

## 52: What goes in a project .gemini/settings.json?

Put settings that the whole team should share, such as project MCP servers, the sandbox choice, or the tool rules for that repo. Commit the file so everyone gets the same behavior. Keep personal items, such as API keys or personal paths, in the user file instead.

## 53: How do you add an MCP server to the settings file?

Add an entry under `mcpServers` with a name as the key. For a local server, give a `command` and an `args` array. For a remote server, give a URL. Restart the CLI or reload the session, then check `/mcp` to confirm that the server is connected.

```json
{
  "mcpServers": {
    "issues": {
      "command": "node",
      "args": ["./tools/issue-server.js"]
    }
  }
}
```

## 54: Why should you avoid putting secrets straight into settings.json?

Settings files are often committed to Git, so a secret in them can leak to everyone with repo access. Read secrets from environment variables instead, and keep those variables in your shell profile or a secret manager. This applies to MCP server headers and tokens too.

## 55: How do you limit which MCP tools the agent can call?

Most MCP server entries can list which tools to include or exclude. You can also control approvals so that tool calls from a server always ask first. Narrowing the tool list keeps the agent away from actions you did not intend to allow, which matters more for servers that can write data.

## 56: What is the difference between a custom command and a GEMINI.md file?

A GEMINI.md file is context that loads automatically at the start of every session. A custom command is a prompt that runs only when you call it by name. Use GEMINI.md for standing rules, and use a custom command for a task you repeat on demand.

## 57: How would you write a custom command that runs a test suite and reports failures?

Create a TOML file in the `commands` folder, such as `commands/test-report.toml`. Set a `description` and a `prompt` that tells the agent to run the test command, read the failures and summarize them with file names. The command then appears as a slash command with the file name as its name.

## 58: What is a hook in Gemini CLI?

A hook is a script that runs at a set point in the agent's workflow, such as before or after a tool runs. Hooks let you add checks, logging or policy rules without changing the model's prompt. Hooks are configured in settings or bundled in extensions, and the docs describe their events and inputs.

## 59: How do hooks in an extension get defined?

An extension keeps its hooks in a `hooks/hooks.json` file inside the extension folder. The manifest file, `gemini-extension.json`, does not hold them. Paths in hook files can use the `${extensionPath}` placeholder so they still work after the extension is installed somewhere else.

## 60: What is a subagent?

A subagent is a helper agent with its own instructions, tools and context window. The main agent can hand it a focused job, such as searching a large codebase, and receive a short result back. This keeps the main chat short and lets the work run with a narrower tool set.

## 61: Why use a subagent instead of one long chat?

Subagents keep large search output out of the main conversation, so the main context stays clean. They also let you limit the tools a helper can use. A separate context is useful for broad research tasks, while small edits are usually faster in the main agent.

## 62: How does Gemini CLI handle a long-running task that might fail halfway?

Turn on checkpointing so the CLI saves a snapshot before it edits files. If the run goes wrong, you can roll back to the snapshot and try again with a better prompt. Combine this with Git commits for work you want to keep.

## 63: Where does Gemini CLI store checkpoints?

Checkpoints are kept in a shadow Git repository under `~/.gemini/history`. This is separate from your project's own Git history, so you do not see extra commits in your repo. Do not delete that folder while you still need a snapshot.

## 64: What does sandboxing protect against?

A sandbox runs the agent's shell commands inside an isolated environment, so a bad command cannot easily change files or reach the network outside the sandbox. It limits damage from mistakes or from a prompt injection in untrusted content. It is not a complete security boundary, so keep it as one layer of defense.

## 65: How do you turn on the sandbox for one run?

Pass the `-s` or `--sandbox` flag when you start the CLI. You can also set the `GEMINI_SANDBOX` environment variable, or set a sandbox option in the settings file. Check the sandbox docs for the methods your machine supports, such as Docker, Podman or the macOS Seatbelt profile.

## 66: Why would you pick Docker or Podman for the sandbox?

Docker and Podman give a container with its own file system and process space, which works on Linux, macOS and Windows where the engine is installed. The macOS Seatbelt option is lighter but only works on macOS. Choose the one your team can run in its CI and on laptops.

## 67: What is the security.toolSandboxing setting?

It controls the separate sandboxing applied to individual tool calls. The docs list a way to turn it off. Only change it if you understand the risk, because it reduces isolation for tools that run commands or touch files.

## 68: How do you point Gemini CLI at a different context file name?

The context settings let you change the file name the CLI looks for. By default it looks for `GEMINI.md`. Use this if your team already keeps instructions in a file with another name, and check the configuration reference for the exact key.

## 69: How does the CLI find GEMINI.md files?

It checks the current folder and then parent folders up to the project root or your home folder. It also loads the global file from the `.gemini` folder in your home directory. Each file it finds is added to the context, so nested folders can add rules for their own module.

## 70: How do you check whether the agent loaded your GEMINI.md file?

Run `/memory show` in the session to see the loaded context. If a rule is missing, check the file name, the folder it sits in and whether the CLI was started from the right directory. Then run `/memory refresh` after you edit the file.

## 71: What is the --include-directories flag used for?

It adds more folders to the workspace the agent can read, beyond the folder you started in. This is useful when a task spans two repos, such as a frontend and a shared API library. Only add folders you want the agent to see.

## 72: How do you run Gemini CLI in a CI job?

Install the CLI with npm in the job, set `GEMINI_API_KEY` from a secret store, and run `gemini -p` with a clear prompt. Use an approval setting that fits the job, and keep the job's permissions as narrow as possible. Capture the output and fail the job on a non-zero exit code.

## 73: Why is non-interactive mode useful for scripts?

Non-interactive mode runs one prompt and prints the answer, so a script can read the output. You can pipe input into the CLI and combine it with other shell tools. This turns the agent into a building block for code review checks, release notes and log analysis.

## 74: How do you get machine-readable output from Gemini CLI?

Use the JSON output option, which the docs describe for scripts. The output then has a fixed structure that a parser can read. Check the flag name in your version, because the exact option has changed over releases.

## 75: What happens when you pipe text into Gemini CLI?

Piped text becomes part of the prompt, so a command such as `git diff | gemini -p "Review this diff"` sends the diff to the model. This is a simple way to give the agent data without writing it to a file first.

## 76: How do you reduce token use in a large repo?

Point the agent at specific files and folders instead of letting it search everything. Keep GEMINI.md short and move long guides into docs the agent reads only when needed. Use `/compress` in long sessions, and start a new session when the task changes.

## 77: What is the role of .geminiignore?

A `.geminiignore` file lists paths the agent should skip, in the same style as `.gitignore`. Use it for build folders, large data dumps and secrets, so they do not end up in the model's context. Check the docs for your version to confirm the file name and support.

## 78: How do you handle secrets in files the agent might read?

Keep `.env` files and private keys out of the project folder the agent scans, or list them in the ignore file. Do not paste secrets into prompts. If a secret is ever sent by mistake, rotate it, because you cannot take back data already sent to the model.

## 79: What is the difference between /chat and /compress?

`/chat` saves the current conversation so you can resume it later. `/compress` shortens the current conversation in place to free up context space. One is for continuing later and the other is for keeping the current session usable.

## 80: How do you run an agent on a remote machine with Gemini CLI?

Run the CLI on the remote host over SSH inside a terminal multiplexer such as tmux, so the session survives a dropped connection. Make sure the remote machine has Node.js and its own credentials. Keep the sandbox on when the remote host is shared.

## 81: What is the role of the GEMINI_API_KEY environment variable?

It holds the API key the CLI uses to call Gemini models without a browser sign-in. The CLI reads it at startup. Set it per project through a shell profile or a tool such as direnv, and never commit it.

## 82: How would you set up Gemini CLI for a team with Vertex AI?

Use Google Cloud project and region settings, and sign in with an account that has access to the Vertex AI API. Set the environment variables for the project and location that the docs list. Team members then use the same billing and quotas through the cloud project.

## 83: How do you control cost with Gemini CLI?

Track usage in the cloud console or the billing report. Choose a model that fits the task, use plan mode for large changes so the agent does not repeat work, and keep prompts short. Set budget alerts in the cloud project, because a runaway loop can use many tokens.

## 84: What is the /stats command for?

The `/stats` command shows session details such as token use and time. It helps you see how much a session cost before you decide to keep using it. Check `/help` in your version for the full list of usage commands.

## 85: How do you find which tools the agent used in a session?

Watch the tool call log that the CLI prints as the agent works. The `/tools` command shows which tools are available. Review each approval prompt, because it lists the exact command or edit the agent wants to run.

## 86: How do you disable a built-in tool?

Use the tool settings in the settings file to exclude a built-in tool, or pass a flag for one run. For example, you can remove the shell tool for a read-only review. Confirm with `/tools` that the tool is gone before you rely on it.

## 87: What is a policy file in Gemini CLI?

A policy file lists rules for what tool calls are allowed, denied or require approval. Teams use it to enforce rules centrally, such as blocking network commands. Check the policy docs for the file format in your version, since this area has been changing quickly.

## 88: How would you stop the agent from editing a particular folder?

Use the policy or tool rules to deny writes inside that folder, and add the folder to the ignore list. Then test by asking the agent to edit a file there and confirm the call is blocked. Do not rely on the prompt alone, because the model can ignore a wish but not a rule.

## 89: What is an approval prompt, and how do you respond to one?

An approval prompt shows the action the agent wants to take, such as an edit diff or a shell command. You can accept it once, accept it for the session, or reject it. Read the command first, especially when it includes a network call or a delete.

## 90: How do you tell the agent to follow a specific coding style?

Write the style rules in GEMINI.md, with a short example of good code. Name the linter and formatter commands the agent should run before it finishes. The agent follows written rules better when they are short, specific and in the project root.

## 91: What is the best way to test a change that the agent made?

Ask the agent to run the project's test suite and linter, then read the diff yourself. Run the app or the tests in your own shell, because the agent's report is not proof. Commit only after you have checked the result.

## 92: Why should you review agent-made commits?

The agent can make mistakes, such as deleting code it did not understand or changing a file you did not mention. Review the diff, check that the tests still pass and look for missing edge cases. A commit message written by the agent may also describe changes incorrectly.

## 93: How do you resume the last session in Gemini CLI?

Use the resume option in the CLI, or load a saved chat with `/chat`. Check `gemini --help` in your version for the exact flag. Resuming is useful when a task spans several days, but start a fresh session if the old context is out of date.

## 94: What is a common reason the agent loses track of a task?

A long session fills the context window, and older details get pushed out or summarized poorly. The fix is to restate the goal, use `/compress`, or start a new session with a short summary. Keeping a plan file in the repo also helps.

## 95: How do you write a good prompt for a code change?

Name the files or folders, state the goal, list the constraints and say how to verify the result. For example, ask it to add a feature in one module, keep the public API the same and run the tests. Specific prompts lead to smaller diffs and fewer surprises.

## 96: How do you ask Gemini CLI to explain unfamiliar code?

Reference the file with `@` and ask a focused question, such as what a function returns or where a value is set. Ask for a short answer first, then ask follow-up questions. This keeps the context small and the answer easy to check.

## 97: What is the difference between the agent's plan and its actions?

The plan describes what the agent intends to do, and actions are the tool calls it makes to carry that out. In plan mode, only the plan is written. Check that the actions match the plan you approved, because the agent can drift from the plan during a long task.

## 98: How do you handle a bad result from the agent?

Do not keep arguing in the same chat. Undo the change with Git or a checkpoint, then restate the task with clearer context or a narrower scope. If the same mistake happens again, add a rule to GEMINI.md so the next session avoids it.

## 99: What is a good way to share a workflow with the team?

Put the workflow in a custom command, a GEMINI.md section or an extension, and commit it to the repo. Document the steps in the README so new people can run it. Review the shared file when the workflow changes, so the team does not drift apart.

## 100: What are the trade-offs of using an extension versus a project-level setting?

A project-level setting is simple and lives in one repo. An extension is reusable across many repos and bundles several features, but it adds one more thing to install, update and trust. Use a project setting for repo-specific rules and an extension for something several teams need.

# Advanced Questions (101-150)

## 101: How is Gemini CLI structured internally?

The project has a CLI package that handles the terminal UI, input and output, and a core package that holds the agent loop, the model client, tool scheduling and the configuration. The core sends prompts to the model, receives tool calls, runs them through the approval layer and feeds results back. Keeping the UI separate lets the same core run in other front ends.

## 102: What happens in one turn of the agent loop?

The CLI builds a request from the conversation, GEMINI.md context and the tool definitions. The model returns text or tool calls. Each tool call goes through the policy and approval checks, runs, and its result is added to the history. The loop repeats until the model returns a final answer without more tool calls.

## 103: How does the CLI decide when a tool call needs approval?

It checks the tool's risk, the approval mode and any policy rules. Read-only tools usually run without a prompt, while edits and shell commands ask by default. Rules in the settings or policy files can override this for a tool, a command pattern or a server.

## 104: How do MCP tools differ from built-in tools in the loop?

Built-in tools run inside the CLI process. MCP tools run in a separate server process, reached over a transport such as stdio or HTTP. The CLI discovers their tool definitions at startup and treats them like any other tool, but failures can come from the server, the transport or the server's own permissions.

## 105: What transports can an MCP server use with Gemini CLI?

The common ones are stdio, where the CLI starts a local process and talks over its standard input and output, and HTTP-based transports for remote servers. The settings entry differs by transport, so check which fields the docs list for each one. Authentication for remote servers is set in the same entry.

## 106: How does the CLI keep long context under control?

It can summarize old turns with `/compress`, trim large tool output and read files in parts. Context windows are large, but cost and latency still grow with the amount sent each turn. A good design keeps the stable instructions in GEMINI.md short and loads big references only when a tool asks for them.

## 107: How do you design a GEMINI.md file for a monorepo?

Keep a short root file with the repo-wide rules, such as the package manager, test commands and commit rules. Add a file in each package for local rules and conventions. The CLI loads files from the current folder up to the root, so running it from a package gives the package file and the root file together.

## 108: How do extension settings get merged with user and project settings?

An extension adds its MCP servers, commands and hooks to the loaded configuration. If an extension and `settings.json` define an MCP server with the same name, the settings file takes precedence. This lets a user or project override an extension without editing the extension itself.

## 109: How do you publish an extension for other people?

Put the extension in a Git repo with a `gemini-extension.json` manifest at the root. Add the prompts, commands, MCP servers or hooks as the manifest and folders describe. Version it with tags, document the required environment variables and test install from a clean machine.

## 110: What does the extension manifest control?

It holds the extension's name, version and description, plus the pointers to its MCP servers and other parts. Hooks go in their own `hooks/hooks.json` file, not in the manifest. Keep the manifest small and let the folder layout carry the rest.

## 111: How would you secure a third-party extension?

Read its source, check which MCP servers and hooks it adds, and look at which environment variables it reads. Pin it to a version or a commit, so an update cannot change its behavior without your review. Run it in the sandbox if it executes shell commands, and remove it when you no longer need it.

## 112: What is prompt injection and why does it matter for Gemini CLI?

Prompt injection is text in a file, web page or tool result that tries to give the model new instructions. The agent reads that text as data, so a malicious README could try to make it leak secrets or run a command. Defenses include approval prompts, sandboxing, narrow tool lists and not granting the agent access to secrets.

## 113: How do you limit the damage from a prompt injection?

Keep the sandbox on, use approval prompts for shell and network tools, and deny access to paths with secrets. Limit MCP servers to the tools the task needs, and avoid running the agent with broad cloud credentials. Assume the model can be tricked and design so that a trick cannot do much.

## 114: How does Gemini CLI handle authentication for MCP servers?

Remote MCP servers can require tokens or OAuth flows. The token should come from an environment variable or secret store, not a file in the repo. Check the server's docs for the login flow, and refresh tokens on a schedule so a leaked old token stops working.

## 115: What is the risk of an MCP server that can write data?

A write-capable server can change external systems, such as a ticket tracker or a database, based on what the model decides. A mistake or an injected instruction can then change production data. Use read-only credentials where possible, require approval for write tools and log the calls.

## 116: How would you audit what the agent did in a session?

Save the session output or the chat, check the Git diff and review the checkpoint history if it is on. Look at each tool call and its result, especially shell commands and MCP writes. In a team setting, run the agent in CI with logs stored for review.

## 117: How do you handle rate limits and quota errors in a long job?

Expect a quota error on busy days, and make the job retry with a backoff. Split large jobs into smaller prompts so each run is short and easy to resume. Check the quota page for your sign-in type, because free and paid tiers have different limits.

## 118: How would you compare two model choices for a task?

Run the same prompt and repo state with each model, capture the diff and test results, and score them on correctness and cost. Keep the prompt and the sandbox settings the same. Use a small set of real tasks from your repo rather than toy prompts.

## 119: How does checkpointing interact with Git?

The checkpoint repo is a separate shadow repo under the home folder, so it does not touch your project's history. It stores a snapshot before edits so you can restore files to that point. Git commits you make yourself are the durable record, while checkpoints are a short-term safety net.

## 120: What are the limits of checkpointing?

A checkpoint only covers the files the CLI was able to snapshot before a change, so it does not cover side effects such as database writes, network calls or changes made by other processes. It is a convenience for file edits, not a full backup. Keep normal backups and Git commits.

## 121: How do you run the agent in an isolated environment for a risky task?

Use the sandbox with a container engine, and run the task in a fresh clone of the repo so your working copy is safe. Give the container only the credentials it needs. Destroy the container and clone after the task, and review the output before merging anything.

## 122: What are the trade-offs of the macOS Seatbelt sandbox?

It is lightweight and does not need a container engine, which makes it fast on a laptop. The downside is that it only works on macOS and its rules cover fewer cases than a container. For strict isolation, a Docker or Podman container is usually stronger.

## 123: Why might gVisor be used as a sandbox runtime?

gVisor (runsc) adds an extra kernel layer between the container and the host, which reduces the attack surface compared with a plain container. It is useful when the agent runs untrusted code. It is more work to set up, and not every tool works the same inside it.

## 124: How do you pick a sandbox for a shared CI runner?

Choose the option that works without interactive setup on Linux, usually a container engine that the runner already has. Keep the job's credentials narrow, and avoid mounting the host Docker socket if you can. Test the sandbox on the runner before you rely on it for a release job.

## 125: What is the difference between the sandbox and the approval modes?

The sandbox limits what a process can do at the operating system level, such as file access and network reach. Approval modes decide whether a human must agree before a tool runs. Both layers help, and neither replaces the other, because an approved command can still be harmful inside the allowed area.

## 126: How do you enforce settings across a whole company?

Enterprise deployments use a system-level settings file that users cannot override in the same way, along with policy files and managed sign-in. Check the enterprise docs for the file location and the keys that can be locked. This keeps rules like sandboxing and MCP allowlists the same on every laptop.

## 127: How do you test a custom command before sharing it?

Run it on a small sample repo and check that the placeholder arguments land where you expect. Test edge cases such as empty input and paths with spaces. Then run it from a clean machine with only the extension installed, to catch hidden dependencies.

## 128: How would you debug a hook that does not run?

Check the hook's event name, the file path in `hooks/hooks.json` and that the script is executable. Confirm the hook's exit code and output format from the docs, because a wrong exit code can block or ignore an action. Run the script by hand with the same input to reproduce the issue.

## 129: What are the risks of a hook that runs on every tool call?

It adds latency to every step, and a slow or failing hook can stall the whole agent loop. A hook with a bug can also block valid actions. Keep hooks fast, log their decisions and add a timeout or a clear failure mode.

## 130: How do you use hooks for a policy check?

A hook can inspect the planned tool call before it runs and block commands that match a bad pattern, such as recursive deletes outside the project. Keep the rule list in version control and test it with a few sample inputs. Remember that a hook is one layer, and the sandbox and approvals still matter.

## 131: What is the best way to version GEMINI.md changes?

Treat it like code. Review changes in pull requests, keep the file short, and note the reason for each rule in the commit message. Re-test the workflow after large edits, because a small wording change can change how the model acts.

## 132: How do you measure whether a GEMINI.md rule helps?

Run a fixed set of tasks with and without the rule, and compare the diffs, the test results and the number of corrections you had to make. A rule that does not change the outcome can be removed. This keeps the file from growing into noise.

## 133: How do you handle conflicting instructions between GEMINI.md files?

Closer files usually win for the area they cover, so a package-level rule can override a root rule for that package. Make conflicts visible by keeping rules in one place where possible, and say which file wins in the root file. Ask the agent to report which instructions it followed when the result is important.

## 134: How would you design a multi-step workflow with Gemini CLI?

Split it into stages, such as plan, implement, test and review, and run each stage as a separate session or a custom command. Use plan mode for the first stage and review its output before the next one. Keep the handoff in a file in the repo so each stage can start clean.

## 135: How do you keep an agent from drifting during a long refactor?

Write the target in the plan with clear acceptance checks, such as tests that must pass and files that must not change. Work in small batches and commit after each one. Restart the session when context gets long, using the plan file as the summary.

## 136: What is the role of tests in agent-driven development?

Tests give the agent a clear signal for whether a change worked, so it can self-check. Good tests also catch regressions when the agent edits code you did not ask it to touch. Without tests, review by a person becomes the only check, which is slower and less reliable.

## 137: How do you handle the agent making the same mistake repeatedly?

Look at what context it used, then fix the root cause. The fix might be a clearer GEMINI.md rule, a missing test, an ignored file that should be excluded or a tool that is misconfigured. Repeating the instruction in the prompt is a weaker fix than changing the setup.

## 138: What causes a session to become slow or expensive?

Large tool output, many file reads, long histories and repeated retries all add tokens. Each turn resends the context, so cost grows with session length. Use focused prompts, compress the history and end the session once the task is done.

## 139: How would you migrate a team from another AI coding agent to Gemini CLI?

Map the rules from the old agent's instruction file into GEMINI.md, convert any custom commands and MCP configs, and check the sandbox and approval settings. Run a pilot on a small repo and compare results. Keep both setups briefly so people can switch back if a task fails.

## 140: What are the main security questions to ask before adopting Gemini CLI?

Ask where the code and prompts are sent, how sign-in and API keys are stored, and what data the model may retain under your plan. Check the sandbox options, the approval defaults and the extension trust model. Share the answers with your security team before wide rollout.

## 141: How do you keep Gemini CLI up to date across a team?

Pin a known version in the team's setup docs or install script, and test upgrades on a pilot group before a wider rollout. Read the changelog for breaking changes to settings keys and command names. Update the shared config files in the same change as the CLI bump.

## 142: How would you use the CLI in a code review workflow?

Run a non-interactive review on the diff of a pull request, and ask for issues by category, such as bugs, security and missing tests. Post the output as a comment for a human to read, and do not let the agent approve or merge. Keep the review prompt in a version-controlled file.

## 143: Why must the human stay in the loop for agent-made changes?

The agent can be wrong in subtle ways that pass tests, such as a changed business rule or a weakened check. A person knows the product intent and the risk. Keep a review step for every merge, and treat agent output as a draft from a junior colleague.

## 144: How do you handle a sandbox that breaks a tool the agent needs?

Find which mount, path or network call the tool needs, and allow only that path. Avoid turning the sandbox off for the whole session. Add a note in the team docs so others know the exception and why it exists.

## 145: How would you design an agent workflow that touches a database?

Give the agent a read-only connection for exploration, and a separate role with narrow write rights for migrations in a test database. Require approval for any write, and never give it production credentials. Use a migration tool and have the agent produce a migration file that a person reviews.

## 146: What metrics would you track for a team using Gemini CLI?

Track task completion rate, number of corrections needed, test pass rate on agent diffs, review time and cost per task. These show whether the agent saves time or just moves work around. Review the numbers each month and adjust GEMINI.md and the tool setup.

## 147: How do you decide when not to use Gemini CLI?

Avoid it for tasks where a wrong change is costly and hard to undo, such as production data fixes or security-sensitive code, unless a strong review step exists. It is also a poor fit for work that needs a fixed, auditable process with no model in the loop. A scripted tool is better there.

## 148: A teammate reports that the agent deleted a folder. What do you do?

First stop the session and check whether the folder is in Git or a checkpoint, then restore it. Find the prompt and approval that led to the delete from the session log. Add a policy rule or ignore entry that blocks that action, and share the lesson in the team's GEMINI.md.

## 149: How would you explain Gemini CLI's security model to a non-engineer?

Say that the agent can read files and run commands only with the permissions you give it, and that you can see and approve each risky step. The sandbox is a fence around what it can touch, and approvals are a person saying yes. Neither one is perfect, so teams keep reviews and backups in place too.

## 150: How do you decide between Gemini CLI, another terminal agent and an IDE assistant?

Consider the task, the repo size, the team's existing tools and the sign-in and data rules. A terminal agent suits scripted tasks, repo-wide refactors and CI jobs. An IDE assistant suits inline completions and quick edits while you read code. Many teams use more than one, and they set rules for each so the outputs stay consistent.
