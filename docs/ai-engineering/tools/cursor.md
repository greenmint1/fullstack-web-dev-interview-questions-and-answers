# Cursor Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Cursor, the AI code editor made by Anysphere. There are 50 easy, 50 moderate and 50 advanced questions. The answers target Cursor 3.x, the release line that started with Cursor 3.0 in April 2026. Cursor ships updates often, so check the release notes at cursor.com/changelog for anything newer than the version these answers describe.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Cursor?](#1-what-is-cursor)
- [2: Who makes Cursor and what is it built on?](#2-who-makes-cursor-and-what-is-it-built-on)
- [3: How is Cursor different from VS Code with a Copilot extension?](#3-how-is-cursor-different-from-vs-code-with-a-copilot-extension)
- [4: What are the main parts of the Cursor window?](#4-what-are-the-main-parts-of-the-cursor-window)
- [5: What is Tab in Cursor?](#5-what-is-tab-in-cursor)
- [6: How do you accept or reject a Tab suggestion?](#6-how-do-you-accept-or-reject-a-tab-suggestion)
- [7: What is inline edit in Cursor?](#7-what-is-inline-edit-in-cursor)
- [8: How do you open the chat panel?](#8-how-do-you-open-the-chat-panel)
- [9: What is the agent in Cursor?](#9-what-is-the-agent-in-cursor)
- [10: What is Ask mode?](#10-what-is-ask-mode)
- [11: What is Plan mode?](#11-what-is-plan-mode)
- [12: What is Debug mode?](#12-what-is-debug-mode)
- [13: What does the at sign do in the chat box?](#13-what-does-the-at-sign-do-in-the-chat-box)
- [14: What is the difference between @file and @folder?](#14-what-is-the-difference-between-file-and-folder)
- [15: What does @codebase do?](#15-what-does-codebase-do)
- [16: What does @docs do?](#16-what-does-docs-do)
- [17: What does @web do?](#17-what-does-web-do)
- [18: What is a model picker and why does it matter?](#18-what-is-a-model-picker-and-why-does-it-matter)
- [19: What can the agent do in the terminal?](#19-what-can-the-agent-do-in-the-terminal)
- [20: How do you undo changes the agent made?](#20-how-do-you-undo-changes-the-agent-made)
- [21: What is Composer in Cursor?](#21-what-is-composer-in-cursor)
- [22: What is the .cursorignore file?](#22-what-is-the-cursorignore-file)
- [23: What are Cursor rules?](#23-what-are-cursor-rules)
- [24: Where do project rules live?](#24-where-do-project-rules-live)
- [25: What is AGENTS.md?](#25-what-is-agentsmd)
- [26: What is the frontmatter in a rule file?](#26-what-is-the-frontmatter-in-a-rule-file)
- [27: What does alwaysApply do in a rule?](#27-what-does-alwaysapply-do-in-a-rule)
- [28: What is a glob in a rule file?](#28-what-is-a-glob-in-a-rule-file)
- [29: What is Privacy mode?](#29-what-is-privacy-mode)
- [30: What is codebase indexing?](#30-what-is-codebase-indexing)
- [31: How do you open Cursor settings?](#31-how-do-you-open-cursor-settings)
- [32: Can you use VS Code extensions in Cursor?](#32-can-you-use-vs-code-extensions-in-cursor)
- [33: What happens when you first open Cursor after installing it?](#33-what-happens-when-you-first-open-cursor-after-installing-it)
- [34: What is the Cursor CLI?](#34-what-is-the-cursor-cli)
- [35: How do you start a new chat?](#35-how-do-you-start-a-new-chat)
- [36: How do you add selected code to a chat?](#36-how-do-you-add-selected-code-to-a-chat)
- [37: How do you review changes the agent made?](#37-how-do-you-review-changes-the-agent-made)
- [38: What is the Problems panel and why does Cursor care about it?](#38-what-is-the-problems-panel-and-why-does-cursor-care-about-it)
- [39: How do you make an agent task more likely to succeed?](#39-how-do-you-make-an-agent-task-more-likely-to-succeed)
- [40: What is Git integration in Cursor?](#40-what-is-git-integration-in-cursor)
- [41: What is the difference between Tab and inline edit?](#41-what-is-the-difference-between-tab-and-inline-edit)
- [42: Does Cursor need an internet connection?](#42-does-cursor-need-an-internet-connection)
- [43: What are the main reasons a developer might choose Cursor?](#43-what-are-the-main-reasons-a-developer-might-choose-cursor)
- [44: What is a context window?](#44-what-is-a-context-window)
- [45: What are tokens and why do they matter in Cursor?](#45-what-are-tokens-and-why-do-they-matter-in-cursor)
- [46: What is a diff in the context of Cursor?](#46-what-is-a-diff-in-the-context-of-cursor)
- [47: Can you use Cursor on more than one computer?](#47-can-you-use-cursor-on-more-than-one-computer)
- [48: What is the difference between a rule and a prompt?](#48-what-is-the-difference-between-a-rule-and-a-prompt)
- [49: What is a good first task to try with Cursor on a new project?](#49-what-is-a-good-first-task-to-try-with-cursor-on-a-new-project)
- [50: What should you check before trusting code from Cursor?](#50-what-should-you-check-before-trusting-code-from-cursor)

### Moderate Questions (51-100)

- [51: How do you write a rule that applies only to test files?](#51-how-do-you-write-a-rule-that-applies-only-to-test-files)
- [52: What is the difference between project rules, user rules and team rules?](#52-what-is-the-difference-between-project-rules-user-rules-and-team-rules)
- [53: What do user rules apply to?](#53-what-do-user-rules-apply-to)
- [54: Who manages team rules and why are they useful?](#54-who-manages-team-rules-and-why-are-they-useful)
- [55: How do AGENTS.md and .cursor/rules work together?](#55-how-do-agentsmd-and-cursorrules-work-together)
- [56: How do nested AGENTS.md files work?](#56-how-do-nested-agentsmd-files-work)
- [57: What does the description field do in a rule?](#57-what-does-the-description-field-do-in-a-rule)
- [58: Why might a rule not apply when you expect it to?](#58-why-might-a-rule-not-apply-when-you-expect-it-to)
- [59: How do you keep rules useful instead of noisy?](#59-how-do-you-keep-rules-useful-instead-of-noisy)
- [60: What is a memory in Cursor?](#60-what-is-a-memory-in-cursor)
- [61: How do you connect an MCP server to Cursor?](#61-how-do-you-connect-an-mcp-server-to-cursor)
- [62: Where does the project MCP configuration live?](#62-where-does-the-project-mcp-configuration-live)
- [63: What are the trade-offs of adding many MCP servers?](#63-what-are-the-trade-offs-of-adding-many-mcp-servers)
- [64: How do you keep MCP tokens out of the repository?](#64-how-do-you-keep-mcp-tokens-out-of-the-repository)
- [65: What is the difference between an MCP tool and @docs?](#65-what-is-the-difference-between-an-mcp-tool-and-docs)
- [66: How do you add a documentation source for @docs?](#66-how-do-you-add-a-documentation-source-for-docs)
- [67: How does indexing treat files listed in .gitignore?](#67-how-does-indexing-treat-files-listed-in-gitignore)
- [68: Why might @codebase return poor results?](#68-why-might-codebase-return-poor-results)
- [69: How do you re-sync the codebase index?](#69-how-do-you-re-sync-the-codebase-index)
- [70: What changes with Privacy mode on for indexing?](#70-what-changes-with-privacy-mode-on-for-indexing)
- [71: How do you choose a model for a task?](#71-how-do-you-choose-a-model-for-a-task)
- [72: What is the trade-off between a fast model and a large model?](#72-what-is-the-trade-off-between-a-fast-model-and-a-large-model)
- [73: Why do long chats cause problems?](#73-why-do-long-chats-cause-problems)
- [74: How do you use Plan mode well?](#74-how-do-you-use-plan-mode-well)
- [75: How would you use Debug mode to fix a flaky test?](#75-how-would-you-use-debug-mode-to-fix-a-flaky-test)
- [76: What are Cloud Agents?](#76-what-are-cloud-agents)
- [77: How do Cloud Agents differ from local agents?](#77-how-do-cloud-agents-differ-from-local-agents)
- [78: How do you start a Cloud Agent task?](#78-how-do-you-start-a-cloud-agent-task)
- [79: What do you need before running Cloud Agents on a private repository?](#79-what-do-you-need-before-running-cloud-agents-on-a-private-repository)
- [80: What is the Cursor CLI good for in automation?](#80-what-is-the-cursor-cli-good-for-in-automation)
- [81: What are the risks of running the Cursor CLI in CI?](#81-what-are-the-risks-of-running-the-cursor-cli-in-ci)
- [82: How do you control which terminal commands the agent can run?](#82-how-do-you-control-which-terminal-commands-the-agent-can-run)
- [83: When is Tab autocomplete a poor fit?](#83-when-is-tab-autocomplete-a-poor-fit)
- [84: What do you do when Tab keeps suggesting the wrong thing?](#84-what-do-you-do-when-tab-keeps-suggesting-the-wrong-thing)
- [85: How do you compare two models on the same task?](#85-how-do-you-compare-two-models-on-the-same-task)
- [86: What makes a good inline edit prompt?](#86-what-makes-a-good-inline-edit-prompt)
- [87: How do you give the agent a reference implementation?](#87-how-do-you-give-the-agent-a-reference-implementation)
- [88: What is a good workflow for a multi-file refactor?](#88-what-is-a-good-workflow-for-a-multi-file-refactor)
- [89: How do you run several agents at once without conflicts?](#89-how-do-you-run-several-agents-at-once-without-conflicts)
- [90: How do you let the agent run the tests?](#90-how-do-you-let-the-agent-run-the-tests)
- [91: What do you do when the agent repeats the same wrong fix?](#91-what-do-you-do-when-the-agent-repeats-the-same-wrong-fix)
- [92: When should you reset the context?](#92-when-should-you-reset-the-context)
- [93: How do you handle a very large file in chat?](#93-how-do-you-handle-a-very-large-file-in-chat)
- [94: Can you add images to a chat?](#94-can-you-add-images-to-a-chat)
- [95: How do you check a UI change the agent made?](#95-how-do-you-check-a-ui-change-the-agent-made)
- [96: How do you keep secrets away from the agent?](#96-how-do-you-keep-secrets-away-from-the-agent)
- [97: How is Ask mode different from Plan mode for a design discussion?](#97-how-is-ask-mode-different-from-plan-mode-for-a-design-discussion)
- [98: How would you use Cursor during code review?](#98-how-would-you-use-cursor-during-code-review)
- [99: How would you measure whether Cursor helps your team?](#99-how-would-you-measure-whether-cursor-helps-your-team)
- [100: What are the main trade-offs of AI-assisted coding for a team?](#100-what-are-the-main-trade-offs-of-ai-assisted-coding-for-a-team)

### Advanced Questions (101-150)

- [101: How does Cursor build context for a chat request?](#101-how-does-cursor-build-context-for-a-chat-request)
- [102: How does the codebase index work at a high level?](#102-how-does-the-codebase-index-work-at-a-high-level)
- [103: Why does the index use content hashes or a tree of hashes?](#103-why-does-the-index-use-content-hashes-or-a-tree-of-hashes)
- [104: What privacy questions should a company ask before adopting Cursor?](#104-what-privacy-questions-should-a-company-ask-before-adopting-cursor)
- [105: How would you secure an agent that uses MCP servers?](#105-how-would-you-secure-an-agent-that-uses-mcp-servers)
- [106: What is prompt injection and how does it apply to coding agents?](#106-what-is-prompt-injection-and-how-does-it-apply-to-coding-agents)
- [107: How do you defend against an agent that runs a dangerous command?](#107-how-do-you-defend-against-an-agent-that-runs-a-dangerous-command)
- [108: What is the risk of a Tab suggestion that adds a dependency?](#108-what-is-the-risk-of-a-tab-suggestion-that-adds-a-dependency)
- [109: How would you design rules for a large monorepo?](#109-how-would-you-design-rules-for-a-large-monorepo)
- [110: How do you decide which rules should be always applied?](#110-how-do-you-decide-which-rules-should-be-always-applied)
- [111: How would you roll out Cursor rules across many repositories?](#111-how-would-you-roll-out-cursor-rules-across-many-repositories)
- [112: What is the trade-off between many small rules and one large rule file?](#112-what-is-the-trade-off-between-many-small-rules-and-one-large-rule-file)
- [113: How do you test whether a rule changes the agent's behavior?](#113-how-do-you-test-whether-a-rule-changes-the-agents-behavior)
- [114: How do Cloud Agents isolate work from your laptop?](#114-how-do-cloud-agents-isolate-work-from-your-laptop)
- [115: What are the main operational risks of Cloud Agents?](#115-what-are-the-main-operational-risks-of-cloud-agents)
- [116: How do you connect a Cloud Agent to an internal system safely?](#116-how-do-you-connect-a-cloud-agent-to-an-internal-system-safely)
- [117: How would you use Cursor CLI in a release pipeline without giving it too much power?](#117-how-would-you-use-cursor-cli-in-a-release-pipeline-without-giving-it-too-much-power)
- [118: What is the impact of model choice on cost at team scale?](#118-what-is-the-impact-of-model-choice-on-cost-at-team-scale)
- [119: How do you avoid vendor lock-in with Cursor?](#119-how-do-you-avoid-vendor-lock-in-with-cursor)
- [120: Why does Cursor being a VS Code fork matter for extensions and security?](#120-why-does-cursor-being-a-vs-code-fork-matter-for-extensions-and-security)
- [121: How do you evaluate Cursor's suggestions objectively?](#121-how-do-you-evaluate-cursors-suggestions-objectively)
- [122: How would you explain the difference between Tab, inline edit and the agent to a new team?](#122-how-would-you-explain-the-difference-between-tab-inline-edit-and-the-agent-to-a-new-team)
- [123: What is the risk of letting Tab accept code too quickly?](#123-what-is-the-risk-of-letting-tab-accept-code-too-quickly)
- [124: How do you write a good review checklist for AI-generated pull requests?](#124-how-do-you-write-a-good-review-checklist-for-ai-generated-pull-requests)
- [125: What is context engineering in the context of Cursor?](#125-what-is-context-engineering-in-the-context-of-cursor)
- [126: How would you debug an agent that keeps ignoring a rule?](#126-how-would-you-debug-an-agent-that-keeps-ignoring-a-rule)
- [127: How does the agent decide when to stop?](#127-how-does-the-agent-decide-when-to-stop)
- [128: What is the difference between a checkpoint and a Git commit?](#128-what-is-the-difference-between-a-checkpoint-and-a-git-commit)
- [129: How would you handle merge conflicts that the agent creates?](#129-how-would-you-handle-merge-conflicts-that-the-agent-creates)
- [130: How do you use the agent for a database migration safely?](#130-how-do-you-use-the-agent-for-a-database-migration-safely)
- [131: What is the best way to onboard a new developer to a codebase with Cursor?](#131-what-is-the-best-way-to-onboard-a-new-developer-to-a-codebase-with-cursor)
- [132: How do you measure the quality of rules over time?](#132-how-do-you-measure-the-quality-of-rules-over-time)
- [133: How does prompt caching affect cost and speed in coding tools?](#133-how-does-prompt-caching-affect-cost-and-speed-in-coding-tools)
- [134: What should a team do when a model update changes the agent's output?](#134-what-should-a-team-do-when-a-model-update-changes-the-agents-output)
- [135: What are the limits of AI-generated tests?](#135-what-are-the-limits-of-ai-generated-tests)
- [136: How would you respond to a security finding in code the agent wrote?](#136-how-would-you-respond-to-a-security-finding-in-code-the-agent-wrote)
- [137: What is the role of linters and type checkers when using an AI editor?](#137-what-is-the-role-of-linters-and-type-checkers-when-using-an-ai-editor)
- [138: How do you keep AI-generated code consistent with a team's style?](#138-how-do-you-keep-ai-generated-code-consistent-with-a-teams-style)
- [139: What is the trade-off of a very large context window?](#139-what-is-the-trade-off-of-a-very-large-context-window)
- [140: How do you handle legacy code with the agent?](#140-how-do-you-handle-legacy-code-with-the-agent)
- [141: What should you do if the agent touches files outside the task?](#141-what-should-you-do-if-the-agent-touches-files-outside-the-task)
- [142: How would you design an approval policy for agent actions in a regulated company?](#142-how-would-you-design-an-approval-policy-for-agent-actions-in-a-regulated-company)
- [143: How do you handle secrets that appear in agent logs or chat history?](#143-how-do-you-handle-secrets-that-appear-in-agent-logs-or-chat-history)
- [144: What is the difference between an agent loop and a single completion?](#144-what-is-the-difference-between-an-agent-loop-and-a-single-completion)
- [145: How do you limit cost on a long agent task?](#145-how-do-you-limit-cost-on-a-long-agent-task)
- [146: What would you check if Cursor is slow on a large monorepo?](#146-what-would-you-check-if-cursor-is-slow-on-a-large-monorepo)
- [147: How would you design a platform for many teams using Cursor and other agents?](#147-how-would-you-design-a-platform-for-many-teams-using-cursor-and-other-agents)
- [148: What is the risk of giving an agent write access to a shared branch?](#148-what-is-the-risk-of-giving-an-agent-write-access-to-a-shared-branch)
- [149: How would you troubleshoot a Cloud Agent that fails during setup?](#149-how-would-you-troubleshoot-a-cloud-agent-that-fails-during-setup)
- [150: What questions would you ask before deciding whether Cursor is the right tool for a team?](#150-what-questions-would-you-ask-before-deciding-whether-cursor-is-the-right-tool-for-a-team)

---

# Easy Questions (1-50)

## 1: What is Cursor?

Cursor is a code editor built for AI-assisted development. It looks and works much like VS Code, and it adds AI features such as autocomplete, a chat panel, inline edits and an agent that can change many files at once.

## 2: Who makes Cursor and what is it built on?

Cursor is made by Anysphere. It is a fork of Visual Studio Code, so the editor layout, keyboard model and most extensions feel familiar to anyone who already uses VS Code.

## 3: How is Cursor different from VS Code with a Copilot extension?

Cursor builds the AI features into the editor itself instead of adding them as one extension. Tab autocomplete, the chat panel, inline edits and the agent all share the same project context, and Cursor controls how that context is collected and sent to the model. VS Code with an extension gets AI through the extension API, which limits what the extension can change in the editor.

## 4: What are the main parts of the Cursor window?

The window has the editor area in the middle, a file explorer on the side, and an AI panel where you chat with the model or run the agent. The terminal and the Problems panel sit at the bottom, as in VS Code. The layout can be moved around, so the AI panel can be docked on either side.

## 5: What is Tab in Cursor?

Tab is Cursor's autocomplete. While you type, it predicts the next few lines of code and shows them as ghost text. It uses your recent edits, the code around the cursor and current linter errors to decide what to suggest.

## 6: How do you accept or reject a Tab suggestion?

Press Tab to accept the suggestion. Keep typing or press Esc to dismiss it. Tab can also suggest a jump to the next place you probably want to edit, so pressing Tab again after an accepted edit may move the cursor there.

## 7: What is inline edit in Cursor?

Inline edit lets you select code, or put the cursor where you want new code, and then describe the change in a small prompt box. Cursor shows the proposed change as a diff in the file, and you accept or reject it. It is best for changes that stay within one file or one function.

## 8: How do you open the chat panel?

Press Cmd+L on macOS or Ctrl+L on Windows and Linux. The chat panel opens on the side and can use the current file, the selected code or the whole project as context. Shortcuts can be changed in the keyboard settings, so check there if the default does not work.

## 9: What is the agent in Cursor?

The agent is a mode where the model reads files, searches the codebase, edits several files, runs terminal commands and checks the results. You describe a task, and the agent works through the steps on its own. It asks for approval before some actions, depending on your settings.

## 10: What is Ask mode?

Ask mode is for questions about the code. The model can read the project and answer, but it does not make edits. It is a good choice when you want an explanation before you decide what to change.

## 11: What is Plan mode?

Plan mode asks the agent to research the task and write a plan first. You can read the plan, change it and then approve it before the agent starts editing. This helps on larger changes where you want to agree on the approach first.

## 12: What is Debug mode?

Debug mode helps you track down a bug. The agent adds logging or runtime checks, asks you to reproduce the problem, and then uses the output from those steps to find the cause. It is useful when the bug depends on runtime behavior that the code alone does not show.

## 13: What does the at sign do in the chat box?

Typing the at sign opens a menu for adding context to a prompt. You pick a file, folder, symbol, docs source, web search or other source, and Cursor includes it with the message. Explicit context like this usually gives better answers than asking the model to search on its own.

## 14: What is the difference between @file and @folder?

@file adds one specific file to the context. @folder adds the files in a folder, and the model reads what it needs from them. Use @file for a narrow question and @folder when the answer depends on how several related files work together.

## 15: What does @codebase do?

@codebase tells Cursor to search the indexed project for code that matches your question, and then send the most relevant parts to the model. It works through the codebase index, so the index needs to be built before the search can find anything.

## 16: What does @docs do?

@docs adds documentation from a source you have added to Cursor, such as a library's official docs. The model can then answer with the right API names and versions instead of guessing from training data. You add docs sources in the settings.

## 17: What does @web do?

@web makes Cursor search the web for your question and use the results in the answer. It is useful for recent changes, like a new release or an error message from a third-party service. Results can be out of date or wrong, so check the sources for anything that matters.

## 18: What is a model picker and why does it matter?

The model picker is the menu where you choose which AI model answers a chat or runs an agent task. Different models trade off speed, cost and reasoning depth. A quick model is fine for small edits, while a stronger model is often better for multi-file changes and hard bugs.

## 19: What can the agent do in the terminal?

The agent can run shell commands in the integrated terminal, such as installing packages, running tests, starting a build or checking the output of a script. It reads the output and uses it in the next step. Commands can be reviewed or approved before they run, depending on your settings.

## 20: How do you undo changes the agent made?

Cursor records checkpoints during agent work. You can restore an earlier checkpoint from the chat history to roll back the files to that point. You can also review each change in the diff view and reject the ones you do not want.

## 21: What is Composer in Cursor?

Composer is the name Cursor uses for its multi-file editing experience. It was introduced as a separate panel and later became part of the agent workflow. The name also refers to Cursor's own coding models, which were built for fast, multi-step code edits.

## 22: What is the .cursorignore file?

.cursorignore is a file in the project root that lists paths Cursor should not index or send to the model. It uses the same pattern style as .gitignore. Use it for large generated folders, secrets, or data files that are not useful to the model.

## 23: What are Cursor rules?

Rules are instructions that Cursor adds to the model's context. They tell the model things like the coding style, which libraries to use and which patterns to avoid. Rules help you avoid repeating the same instructions in every chat.

## 24: Where do project rules live?

Project rules live in the .cursor/rules folder in the repository. Each rule is a file with the .mdc extension, and the file can be committed to Git so the whole team shares it. A plain .md file in that folder is not read as a rule because the rule metadata is stored in the frontmatter.

## 25: What is AGENTS.md?

AGENTS.md is a plain Markdown file in the project root with instructions for AI coding agents. Cursor reads it, and many other tools read it too. Use it for general project notes, such as how to run tests and the main folder layout, when you do not need scoped rules.

## 26: What is the frontmatter in a rule file?

Frontmatter is a block at the top of an .mdc file between two lines of three dashes. It stores the rule's metadata, such as a description, a list of file globs and the alwaysApply flag. Cursor uses these fields to decide when the rule should be included.

## 27: What does alwaysApply do in a rule?

When alwaysApply is set to true, the rule is included in every chat or agent request. When it is false, Cursor includes the rule only when the description or the glob matches the current task. Use alwaysApply for rules that apply across the whole project, and globs for rules that only apply to some files.

## 28: What is a glob in a rule file?

A glob is a file pattern, such as src/**/*.tsx, that tells Cursor which files a rule applies to. When you open or edit a file that matches the pattern, the rule is added to the context. Globs keep the context small by sending only the rules that matter for the current files.

## 29: What is Privacy mode?

Privacy mode is a setting that stops Cursor from storing your code on its servers or using it for training. When it is on, some features that need to store or sync data may be limited. Check the current Privacy mode terms in the Cursor settings and on the official site, because the rules can change.

## 30: What is codebase indexing?

Indexing splits the project into chunks, creates embeddings for those chunks and stores them so that the @codebase search and other features can find relevant code quickly. Cursor updates the index as files change. Large projects can take a while to index the first time.

## 31: How do you open Cursor settings?

On macOS, open the Cursor menu and choose Settings. On Windows and Linux, use File and then Preferences. The AI settings, rules, models, MCP servers and indexing options are all in that settings area.

## 32: Can you use VS Code extensions in Cursor?

Most VS Code extensions work in Cursor, because it is built on VS Code. Cursor reads extensions from its own extension registry, so a few extensions that are only on the Microsoft marketplace may not be available. Check the extension page before you rely on one.

## 33: What happens when you first open Cursor after installing it?

Cursor offers to import your settings, keyboard shortcuts and extensions from VS Code. You can accept or skip the import. After that, you sign in to a Cursor account to use the AI features, and you choose a plan that sets your usage limits.

## 34: What is the Cursor CLI?

The Cursor CLI lets you run the Cursor agent from a terminal without opening the editor. It is useful for scripts, remote servers and quick tasks in an existing shell. The CLI uses the same models and rules as the editor, so a rule you add in the project applies there too.

## 35: How do you start a new chat?

Use the new chat button in the AI panel, or the shortcut for a new chat. A new chat starts with an empty history, so the model does not remember what you said in the earlier chat. Start a new chat when the topic changes, because a long old chat can make answers worse.

## 36: How do you add selected code to a chat?

Select the code in the editor and use the add to chat command, or drag the selection into the chat box. Cursor adds the selection and the file name to the message. This is a fast way to ask about one function without adding the whole file.

## 37: How do you review changes the agent made?

After the agent edits files, Cursor shows the changed files and a diff for each one. You can accept or reject a single change or the whole set. Always review the diff before you commit, because the agent can make changes that look right but do not match your intent.

## 38: What is the Problems panel and why does Cursor care about it?

The Problems panel lists errors and warnings from the language servers and linters. Cursor reads these errors and can use them as context, so the model knows about type errors or lint failures without you pasting them. Tab also uses linter errors when it suggests code.

## 39: How do you make an agent task more likely to succeed?

Give a clear goal, name the files or folders that matter, and say how you want to check the result, such as running a test command. Keep each task small enough to review. A good prompt with clear limits usually beats a vague request for a big rewrite.

## 40: What is Git integration in Cursor?

Cursor uses the Git features that VS Code already has, such as the source control panel, diffs, staging and commits. Cursor's AI can also help write commit messages and explain changes. The Git history is a useful way to check what the agent changed.

## 41: What is the difference between Tab and inline edit?

Tab suggests code as you type and works best for the next few lines. Inline edit applies a change you describe to a selected block of code. Use Tab for small, fast completions and inline edit when you know the change you want.

## 42: Does Cursor need an internet connection?

The AI features need an internet connection because the models run on remote servers. The editor itself works offline like VS Code does. Without a connection you can still edit, search and use Git, but the AI parts will not respond.

## 43: What are the main reasons a developer might choose Cursor?

Developers often choose Cursor for fast inline completions, a chat that can see the project, an agent that handles multi-file tasks, and the familiar VS Code setup. Teams also like the shared rules and the ability to change models. The right choice still depends on the project, the team's workflow and the budget.

## 44: What is a context window?

A context window is the amount of text a model can read in one request. Cursor fills it with your message, the files you attached, rules, and search results. When the window is full, the model may miss details, so adding less but more relevant context often helps.

## 45: What are tokens and why do they matter in Cursor?

Tokens are the small pieces of text that a model reads and writes. Usage limits, speed and cost are measured in tokens. Large file attachments and long chats use many tokens, so keeping context focused saves usage.

## 46: What is a diff in the context of Cursor?

A diff shows the lines that were removed and added in a file. Cursor uses diffs to show proposed edits from Tab, inline edit and the agent. Reviewing the diff is the main way to check what the AI wants to change.

## 47: Can you use Cursor on more than one computer?

Yes. You sign in to the same account on each computer and sync your settings. Project rules in the repository travel with the code through Git. Local settings like keyboard shortcuts may need to be set up again on each machine.

## 48: What is the difference between a rule and a prompt?

A prompt is the message you type for one request. A rule is a standing instruction that Cursor adds to many requests automatically. Put things you repeat in every chat, such as coding style, into a rule instead of a prompt.

## 49: What is a good first task to try with Cursor on a new project?

Start with a small, low-risk task like writing a unit test for one function, explaining a module or fixing a clear lint error. This lets you see how the model reads the code before you ask it for larger changes. Review every diff until you know how it behaves.

## 50: What should you check before trusting code from Cursor?

Read the diff, run the tests and the linter, and check that the change matches the request. Look for invented function names, missing error handling and changes outside the scope you asked for. The AI can write confident code that is wrong, so treat its output like a pull request from a new teammate.

# Moderate Questions (51-100)

## 51: How do you write a rule that applies only to test files?

Create a rule file in .cursor/rules with a glob that matches the test files, such as **/*.test.ts. Set alwaysApply to false and write a short description. When a test file is open or in the context, Cursor adds the rule, and other files do not get the extra text.

## 52: What is the difference between project rules, user rules and team rules?

Project rules live in the repository, so they are shared through Git and apply to that project only. User rules are personal preferences that follow you across projects. Team rules are set centrally for an organization and are available on team and enterprise plans.

## 53: What do user rules apply to?

User rules are set in the Cursor settings and apply to your own chats and agent runs in every project. Use them for personal habits, such as how you like answers formatted or which language you prefer for explanations. They are not shared with teammates.

## 54: Who manages team rules and why are they useful?

Team rules are managed by an admin in the Cursor dashboard. They apply to every member of the team, so the company can enforce things like security guidance or approved libraries without editing each repository. They are useful for standards that should not depend on each developer remembering them.

## 55: How do AGENTS.md and .cursor/rules work together?

Both add instructions to the model's context. AGENTS.md is a single plain Markdown file with general notes. Rules in .cursor/rules can be scoped by glob or description, so they only load when relevant. Keep the general project notes in AGENTS.md and the file-specific rules in .cursor/rules.

## 56: How do nested AGENTS.md files work?

Some teams put an AGENTS.md in a subfolder, such as a package in a monorepo. The closest file to the edited code adds its instructions on top of the root file. When two files disagree, the more specific file usually wins. Check the current Cursor docs before you rely on nested files, because support has changed over time.

## 57: What does the description field do in a rule?

When a rule has alwaysApply set to false and no globs, the model reads the description to decide whether the rule is relevant to the task. A clear description, such as "Rules for writing database migrations", helps the rule load at the right time. A vague description like "Misc rules" means the rule may never load.

## 58: Why might a rule not apply when you expect it to?

The glob may not match the file path, the alwaysApply flag may be false with no matching description, or the file may not have the .mdc extension. The rule may also be too far down the context list if the chat has many other files. Check the rule in the settings view, and test with a small prompt.

## 59: How do you keep rules useful instead of noisy?

Keep each rule short and specific. Write what the model should do and why, with one or two examples when needed. Delete rules that no longer match the code, because outdated rules can push the model in the wrong direction.

## 60: What is a memory in Cursor?

A memory is a fact or preference that Cursor keeps for later chats, so you do not have to repeat it. Memories are created from your chats or added by you. They are different from rules, which are instructions you write and can commit to the repository. Check the Cursor docs for how memories are stored and how to view or delete them.

## 61: How do you connect an MCP server to Cursor?

Add the server in the Cursor settings under the MCP section, or write its entry in an mcp.json file. The entry gives the command or URL that starts the server and any environment variables it needs. After you save, Cursor starts the server and lists its tools so the agent can call them.

## 62: Where does the project MCP configuration live?

A project-level configuration can live in a .cursor/mcp.json file in the repository. Cursor also reads a user-level file for servers you use everywhere. Commit only the parts that every developer needs, and keep personal tokens out of the shared file.

## 63: What are the trade-offs of adding many MCP servers?

Each server adds tools to the context, so the model has more choices and more text to read. This can slow answers and lead to wrong tool picks. Add only the servers a project needs, and disable the ones you are not using.

## 64: How do you keep MCP tokens out of the repository?

Store tokens in environment variables or in the local user settings, not in a file that Git tracks. Reference the variable name in the MCP config. Add any local config file to .gitignore, and rotate the token if it was ever committed.

## 65: What is the difference between an MCP tool and @docs?

@docs adds a documentation source as read-only context that the model can look at. An MCP tool lets the agent call an external system, such as a database, a ticket tracker or a deployment API, and take actions or fetch live data. Use @docs for reference text and MCP for live data or actions.

## 66: How do you add a documentation source for @docs?

Open the docs settings in Cursor and add a source by its URL. Cursor crawls and indexes the pages, which can take some time. Once indexed, you can mention the source with @docs in a chat, and the model uses those pages when it answers.

## 67: How does indexing treat files listed in .gitignore?

Cursor respects .gitignore, so files ignored by Git are usually not indexed. You can add more exclusions in .cursorignore for paths that Git tracks but the model should not read. Keep the two files in sync for generated code and vendored folders.

## 68: Why might @codebase return poor results?

The index may be stale, the project may be too large to index fully, or the question may use words that do not match the code. The search also depends on how the code is split into chunks. Try a more specific question, mention the folder with @folder, or re-sync the index.

## 69: How do you re-sync the codebase index?

Use the indexing controls in the Cursor settings to resync or rebuild the index. A resync is useful after a big branch switch, a large rename or a long period without changes. Check the indexing status to confirm it is finished before you rely on @codebase.

## 70: What changes with Privacy mode on for indexing?

Privacy mode affects whether code is stored on Cursor's servers. Indexing may still run locally, but some features that rely on remote storage can behave differently. Read the current policy and the settings page to see what is allowed for your plan and team.

## 71: How do you choose a model for a task?

Pick a fast model for small, well-defined edits and autocomplete-like tasks. Pick a stronger reasoning model for multi-file changes, unfamiliar code or hard bugs. Watch the usage and cost, because the stronger models often use more of your limits.

## 72: What is the trade-off between a fast model and a large model?

Fast models answer quickly and use fewer resources, but they may miss details in large changes. Large models reason better over many files, but they take longer and can cost more. Many developers start with a fast model and switch when the first answer is weak.

## 73: Why do long chats cause problems?

A long chat fills the context window with old messages, which can push out useful code and rules. The model may then mix up earlier decisions or repeat mistakes. Start a new chat for a new topic, and write a short summary of the decisions you want to keep.

## 74: How do you use Plan mode well?

Describe the goal, the constraints and the files that matter. Read the plan and correct any wrong assumptions before you approve it. Plan mode is most useful when the change touches many files, because a bad plan is cheaper to fix than a bad diff.

## 75: How would you use Debug mode to fix a flaky test?

Describe the failing test and how often it fails, then let Debug mode add logging or checks around the test. Run the test several times to collect output from failing and passing runs. Use the results to find the timing or shared state issue before you change the code.

## 76: What are Cloud Agents?

Cloud Agents are agents that run on remote virtual machines instead of your laptop. Each agent gets its own environment, so it can work on a task while you do something else. Cursor used the name Background Agents for the same idea before the rename.

## 77: How do Cloud Agents differ from local agents?

A local agent runs in your editor and uses your files and terminal. A Cloud Agent runs in a separate machine with a copy of the repository, so your machine stays free and the work can continue in the background. The Cloud Agent usually opens a branch or pull request with the result for you to review.

## 78: How do you start a Cloud Agent task?

You can start one from the Cursor web agents page or from the editor, by choosing the cloud option for a task. Give it the goal, the repository and the branch to work from. Follow its progress in the agent list and review the output before you merge anything.

## 79: What do you need before running Cloud Agents on a private repository?

You connect your Git provider to Cursor and grant access to the repository. Team admins may need to allow the feature for the team. The agent also needs the setup steps for the project, such as installing dependencies, so the tests can run inside its environment.

## 80: What is the Cursor CLI good for in automation?

The CLI can run an agent task from a script, a server or a CI job, and print the result. It suits repeatable tasks like updating dependencies or writing release notes. Keep the task narrow, because a script cannot answer questions when the agent gets stuck.

## 81: What are the risks of running the Cursor CLI in CI?

The agent can run shell commands and change files, so a bad prompt or a prompt injection in the input could cause damage. Give the job the smallest token and permissions it needs, run it on a branch, and require a human review before the changes merge. Never give production secrets to an agent job.

## 82: How do you control which terminal commands the agent can run?

Cursor has settings for command approval and an allowlist of commands the agent may run without asking. Keep destructive commands, such as deletes or force pushes, out of the allowlist. Review the approval prompts instead of approving everything by default.

## 83: When is Tab autocomplete a poor fit?

Tab can be a poor fit when you write code that needs careful thought, such as a security check or a complex algorithm. Its suggestions can look right and still be wrong. You can dismiss suggestions and write the logic yourself when correctness matters more than speed.

## 84: What do you do when Tab keeps suggesting the wrong thing?

Check the surrounding code for misleading comments or stale names, because Tab reads them. Clear or fix the linter errors, which can add noise to the context. If the problem continues, turn off Tab for that file type or try a different editing approach.

## 85: How do you compare two models on the same task?

Run the same prompt with each model in a fresh chat, using the same files and rules. Compare the diffs for correctness, scope and style, and run the tests on each result. Record the cost or usage so the comparison includes both quality and price.

## 86: What makes a good inline edit prompt?

A good inline edit prompt says what to change, what must stay the same and any constraint on the result. For example, "Replace the loop with a map call, keep the return type, and do not change the error handling." Short, specific prompts usually give cleaner diffs than broad ones.

## 87: How do you give the agent a reference implementation?

Attach an existing file or folder that already does a similar job, and say what to copy the pattern from. The agent then follows the same naming, error handling and tests. This works better than describing the pattern in words, because the model can see the real code.

## 88: What is a good workflow for a multi-file refactor?

Start in Plan mode and agree on the steps. Ask the agent to change one layer at a time, run the tests after each step, and review each diff before you move on. Keep the commits small so a bad step is easy to revert.

## 89: How do you run several agents at once without conflicts?

Use separate Git worktrees or branches, so each agent edits its own copy of the code. Give each agent a narrow task that does not touch the same files as another. Merge the results one at a time and run the tests after each merge.

## 90: How do you let the agent run the tests?

Tell the agent the exact test command, such as the project's npm test script, and ask it to run the tests after each change. Give it the expected result, so it knows when to stop. Watch for the agent changing the tests to make them pass, and reject that kind of change.

## 91: What do you do when the agent repeats the same wrong fix?

Stop the run and start a new chat with a summary of what failed and why. Give the agent the exact error output and the file it should look at. If it still loops, make the change yourself or split the task into smaller steps.

## 92: When should you reset the context?

Reset the context when the chat has grown long, the topic has changed or the model starts to contradict itself. A new chat with a short summary of the decisions is usually better than continuing a messy thread. Resetting costs little and often improves the answers.

## 93: How do you handle a very large file in chat?

Do not attach the whole file if you only need one part. Select the relevant section and add that to the chat, or use @file for the file and describe the function you want the model to focus on. Smaller context gives sharper answers and uses fewer tokens.

## 94: Can you add images to a chat?

Yes. You can paste or attach a screenshot, such as a UI bug or a design mock-up, and ask the model to match it. Images help with visual layout problems that are hard to describe in text. Check the result in the browser, because the model can misread small text or spacing.

## 95: How do you check a UI change the agent made?

Run the app and look at the page yourself, or use a browser test that checks the layout. Some agent setups can open a browser and take screenshots, but the output still needs a human check. Do not trust the model's description of a layout until you have seen it.

## 96: How do you keep secrets away from the agent?

Put secret files in .cursorignore, store values in an environment file that is excluded from indexing, and never paste keys into the chat. Review any command the agent wants to run that reads environment values. Rotate a key right away if it appears in a chat log.

## 97: How is Ask mode different from Plan mode for a design discussion?

Ask mode answers questions about the current code and does not produce a plan. Plan mode researches the task and writes a step-by-step plan that you can edit and approve. For a design discussion, use Ask to understand the current code and Plan to agree on the next steps.

## 98: How would you use Cursor during code review?

Use the agent to summarize the diff, explain risky changes and suggest tests you might be missing. Cursor also has a code review feature, so check its current docs for setup and behavior. Keep the human reviewer in charge of the final decision.

## 99: How would you measure whether Cursor helps your team?

Track measures like cycle time, review time, defect rate and how often AI-written code is reverted. Compare the same team before and after the change, and ask developers how they feel about the tools. Use the data to guide training and rules, not to rank individuals.

## 100: What are the main trade-offs of AI-assisted coding for a team?

AI tools can speed up routine work, reduce boilerplate and help people learn unfamiliar code. They can also produce code that looks right but is subtly wrong, encourage large unreviewed changes and hide knowledge in prompts that no one maintains. Set review rules, keep changes small and make sure developers can explain every line they merge.

# Advanced Questions (101-150)

## 101: How does Cursor build context for a chat request?

Cursor collects the parts it thinks the model needs: the message, the attached files and selections, matching rules, results from @codebase or other searches, and recent edits. It ranks and trims these pieces to fit the model's context window. Explicit context from the user usually takes priority over what Cursor finds on its own.

## 102: How does the codebase index work at a high level?

Cursor splits files into chunks, computes embeddings for them and stores the vectors with file paths so a query can find similar chunks. The client watches for file changes and updates only what changed. Searching the index returns chunks that match the question, which then go to the model.

## 103: Why does the index use content hashes or a tree of hashes?

Hashes let the client detect which files changed without comparing every file byte by byte. A tree of hashes lets it find the changed branches quickly and send only those updates. This keeps re-indexing fast on large repositories, but the exact algorithm is an internal detail that can change.

## 104: What privacy questions should a company ask before adopting Cursor?

Ask where code is stored, whether it is used for training, how long logs are kept and whether Privacy mode can be enforced for all users. Ask about subprocessors, data residency and the process for deleting data. Check the current terms and security documents, because the answers depend on the plan.

## 105: How would you secure an agent that uses MCP servers?

Treat every MCP server as code with access to your data. Use the smallest set of tools, give each server a token with minimal scope, and review what it can do. Log tool calls, and require approval for actions that write data or spend money.

## 106: What is prompt injection and how does it apply to coding agents?

Prompt injection happens when text in a file, web page, issue or tool output tries to give the agent new instructions. A coding agent reads a lot of untrusted text, so a hidden comment could ask it to leak a key or run a command. Limit the agent's tools, require approval for shell commands and never let it act on untrusted content without review.

## 107: How do you defend against an agent that runs a dangerous command?

Use a command allowlist, run the agent in a sandboxed environment for risky tasks and keep the user's home directory and credentials out of reach. Review approval prompts for commands that delete files, change permissions or send network requests. Use a separate machine or container for any agent run with broad permissions.

## 108: What is the risk of a Tab suggestion that adds a dependency?

Tab can suggest an import of a package that does not exist, or a package with a similar name that an attacker has published. This is a form of slopsquatting, where a model's invented name is registered by someone else. Check every new import against the lockfile and the package registry before you install anything.

## 109: How would you design rules for a large monorepo?

Put shared standards in a root AGENTS.md or a small set of always-on rules. Put package-specific guidance in scoped rules with globs, so each package only loads its own instructions. Review the rules during code review, because a stale rule in one package can mislead the agent in many places.

## 110: How do you decide which rules should be always applied?

Only rules that apply to every task should set alwaysApply to true. Each always-applied rule uses context in every request, so long rules slow the model and crowd out code. Move anything that only matters for some files into a glob-scoped or description-based rule.

## 111: How would you roll out Cursor rules across many repositories?

Start with a template set of rules that the platform team owns, and copy it into each repository through a script or a pull request. Keep repository-specific rules separate, so updates to the shared rules are easy to apply. Track which repositories have the latest version, and review rule changes like code.

## 112: What is the trade-off between many small rules and one large rule file?

Many small scoped rules keep the context focused, so each request loads only the relevant guidance. One large file is easier to read, but it can flood the context and mix unrelated instructions. Scoped rules need more care to keep the globs and descriptions correct.

## 113: How do you test whether a rule changes the agent's behavior?

Write a fixed set of prompts for the task the rule covers, and run them with and without the rule. Score each answer against a checklist, such as whether it used the right library or followed the error handling pattern. Repeat the test after each change to the rule, because model updates can shift behavior too.

## 114: How do Cloud Agents isolate work from your laptop?

Each Cloud Agent runs in its own virtual machine with a copy of the repository. It does not share your local files, your shell history or your local credentials. Any secrets it needs must be provided through the environment setup for that agent, which limits what it can reach.

## 115: What are the main operational risks of Cloud Agents?

The agent can create many branches or pull requests, use up usage quotas quickly and access services through MCP tools that have broad permissions. Long runs can also drift from the original goal. Set a clear task size, limit concurrent runs and review every output as you would a teammate's branch.

## 116: How do you connect a Cloud Agent to an internal system safely?

Create a service account with read-only access where possible, scope its token to one system, and store the token in the agent's secret settings. Review each tool the agent can call, and block write actions unless a person approves them. Log all requests the agent makes to the internal system.

## 117: How would you use Cursor CLI in a release pipeline without giving it too much power?

Run the agent on a short-lived runner with no production secrets, and limit the command allowlist to build and test steps. The agent can draft changelog text or check a diff, while a human approves the final release. Store the output as an artifact, so the decision trail is easy to audit.

## 118: What is the impact of model choice on cost at team scale?

A team that sends many long requests to large models can use up its usage budget quickly. Choosing a fast model for routine tasks and a stronger model for hard tasks can reduce the average cost. Track usage per team or per project so the choice can be tuned with real data.

## 119: How do you avoid vendor lock-in with Cursor?

Keep project knowledge in files that any tool can read, such as AGENTS.md, docs and test suites, not only in Cursor-specific rules. Use standard Git workflows, standard linters and standard test runners. This makes it easy to move to another editor or agent later.

## 120: Why does Cursor being a VS Code fork matter for extensions and security?

Because Cursor is a fork, its extension host and marketplace can differ from Microsoft's VS Code. Some extensions may behave differently, or may not be available. Install only extensions you trust, check their permissions and keep the editor updated, since a fork has its own release schedule.

## 121: How do you evaluate Cursor's suggestions objectively?

Build a benchmark of real tasks from your codebase, such as bug fixes and small features with known good solutions. Measure whether the tests pass, how much a human must edit, and how long the work takes. Compare results across models and rule sets, and repeat the test when the tools change.

## 122: How would you explain the difference between Tab, inline edit and the agent to a new team?

Tab is a fast, low-scope completion while you type. Inline edit is a targeted change inside a selection, with a diff to review. The agent is for tasks that need multiple files, tool calls and a loop of trial and error. Each one has a different risk level, so the review habits should change with the tool.

## 123: What is the risk of letting Tab accept code too quickly?

Fast acceptance can add subtle bugs, such as a wrong edge case or a copied pattern that does not fit. It can also hide the reasoning behind the code, so later readers have no idea why it was written that way. Teams should expect developers to read each accepted suggestion as if they wrote it.

## 124: How do you write a good review checklist for AI-generated pull requests?

Ask the author to say which parts were generated, which tests cover them and what the model was asked to do. Check for invented APIs, unneeded dependencies, changes outside the task and missing error paths. Require a human to explain the core logic in the review.

## 125: What is context engineering in the context of Cursor?

Context engineering is the work of choosing what the model sees, in what order and in what amount. It covers rules, attached files, search results and the length of the chat. Good context engineering often matters more for answer quality than the choice of model.

## 126: How would you debug an agent that keeps ignoring a rule?

Check that the rule file has the right extension and frontmatter, and that its glob or description matches the current task. Ask the agent to quote the rules it used, and reduce other context that competes with the rule. If the rule still does not apply, move the key instruction into AGENTS.md or a broader rule.

## 127: How does the agent decide when to stop?

The agent usually stops when it believes the task is done, when it hits a limit on steps or time, or when it needs a decision from the user. It may also stop when a command fails repeatedly. Clear success criteria, such as a passing test command, help it stop at the right point.

## 128: What is the difference between a checkpoint and a Git commit?

A checkpoint is an internal snapshot that lets you roll back agent edits in the editor. A Git commit is a permanent record that is shared with the team and lives in the repository history. Commit your own work at stable points, and do not rely on checkpoints as your only backup.

## 129: How would you handle merge conflicts that the agent creates?

Ask the agent to explain each conflict and propose a resolution, but make the final choice yourself. Check the result with the tests and compare it against both branches. For complicated merges, a person should own the decision and the agent should only help with the mechanics.

## 130: How do you use the agent for a database migration safely?

Start by asking for a plan that lists every schema change and its rollback. Run the migration against a copy of the database first, and check the results. Never let the agent run a migration against production without a person reviewing the exact SQL.

## 131: What is the best way to onboard a new developer to a codebase with Cursor?

Give them the project's AGENTS.md, the scoped rules, and a short tour of the main folders. Ask them to use Ask mode to explain modules before they make any changes. Pair them on a small first task so they can see how the team reviews agent output.

## 132: How do you measure the quality of rules over time?

Track how often the agent's changes need rework in areas covered by a rule, and ask developers which rules they ignore. Remove rules that do not change results, and update rules when the code moves. Treat the rules as a living part of the codebase with an owner and a review process.

## 133: How does prompt caching affect cost and speed in coding tools?

Many model providers cache the start of a repeated prompt, so the same rules and files cost less when they repeat in each request. Stable context at the top of a prompt makes cache hits more likely. Changing the order of the context often, or adding random text, can reduce the benefit.

## 134: What should a team do when a model update changes the agent's output?

Run the team's benchmark of rules and tasks against the new model before you move everyone over. Compare the failures and the cost. If the new model is worse for some tasks, pin the older model for those tasks where the tool allows it.

## 135: What are the limits of AI-generated tests?

An agent can write tests that pass for the wrong reason, such as asserting the current output without checking the requirement. It can also skip edge cases and mock too much. Review each test for what it actually checks, and run the tests against a broken version of the code to see whether they fail.

## 136: How would you respond to a security finding in code the agent wrote?

Treat it like any other security issue. Fix the root cause, add a test that fails before the fix, and check similar code for the same pattern. Add a rule or a lint check if the same mistake could appear again, so the team learns from it.

## 137: What is the role of linters and type checkers when using an AI editor?

They give the agent and the human a fast, objective check. Tab and the agent can read their errors, so a strict type checker helps the model avoid wrong code. A strong set of linters and tests is one of the best defenses against confident but wrong AI output.

## 138: How do you keep AI-generated code consistent with a team's style?

Put the style rules in the linter and formatter config, and mention the key conventions in the project rules. Run the formatter before every commit, so the diff shows only the real changes. Ask the agent to follow an existing file as a model when the style is unusual.

## 139: What is the trade-off of a very large context window?

A large window lets the model read more code at once, which helps with big refactors. But it costs more, can be slower and may still lose details in the middle of long input. Feeding only the relevant files often gives better results than feeding everything.

## 140: How do you handle legacy code with the agent?

Start by asking for a summary of the modules and their tests. Add characterization tests before any change, so the agent's edits can be checked against the current behavior. Make small changes behind the tests, and avoid asking for a full rewrite of untested code.

## 141: What should you do if the agent touches files outside the task?

Reject those changes in the diff view and restate the scope in the next prompt. Add a rule or a note about the protected files if it happens often. If the agent keeps wandering, make the scope explicit with a list of files it may edit.

## 142: How would you design an approval policy for agent actions in a regulated company?

Classify actions by risk, such as reading code, editing code, running tests, touching infrastructure and sending data out. Allow low-risk actions by default, and require a named approver for high-risk ones. Keep an audit log of approvals and the reasons, and review the policy on a fixed schedule.

## 143: How do you handle secrets that appear in agent logs or chat history?

Assume the value is compromised, rotate it and remove it from the logs where possible. Find the source that exposed it, such as a file that was not ignored, and fix that path. Update the policy so the secret stays out of indexed files and prompts.

## 144: What is the difference between an agent loop and a single completion?

A single completion is one request and one answer. An agent loop sends the model a request, runs the tool calls it asks for, adds the results to the context and repeats until it stops. The loop can fix its own mistakes, but it can also drift, so it needs clear limits.

## 145: How do you limit cost on a long agent task?

Set a clear goal and stop condition, use a smaller model for routine steps and cap the number of steps or runs when the tool allows it. Watch the usage during the task, and stop it if the agent keeps retrying the same step. Break large jobs into smaller tasks with their own checks.

## 146: What would you check if Cursor is slow on a large monorepo?

Check the indexing status, the size of the attached context, the number of MCP servers and the size of the rules that always apply. Exclude generated folders and large binary files with .cursorignore. Restart the editor after big changes to the dependency tree, and measure before and after each fix.

## 147: How would you design a platform for many teams using Cursor and other agents?

Provide a shared set of rules, MCP servers and approved models, managed centrally. Give each team a clear way to add its own rules and sources, with review. Track usage, cost and incidents, and keep the policy the same for all agent tools so the team does not have to learn many rule formats.

## 148: What is the risk of giving an agent write access to a shared branch?

The agent can push changes that other people did not review, and a bad change can break the build for the whole team. It can also overwrite work if it runs a force push or resets history. Let the agent work on its own branch and open a pull request, and block force pushes on protected branches.

## 149: How would you troubleshoot a Cloud Agent that fails during setup?

Read the setup log to see which step failed, such as installing dependencies or starting a service. Reproduce the same steps in a clean environment on your machine, then fix the setup file or the missing secret. Once the setup works, rerun the task with a small goal to confirm the agent can finish.

## 150: What questions would you ask before deciding whether Cursor is the right tool for a team?

Ask about the stack, the team's review habits, the security and privacy needs, and the budget for usage. Check whether the team needs local or cloud agents, how it will manage rules and MCP servers, and how it will measure results. Run a short pilot with real tasks, and compare the outcome against the current workflow before you decide.
