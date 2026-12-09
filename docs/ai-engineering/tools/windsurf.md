# Windsurf Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers cover Windsurf, the AI code editor built around the Cascade agent, as it is documented in late 2026. Windsurf ships updates often and its product name and settings have changed over time, so check the official changelog for the newest version before you rely on a menu name or file path.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Windsurf?](#1-what-is-windsurf)
- [2: Who makes Windsurf?](#2-who-makes-windsurf)
- [3: What is Cascade?](#3-what-is-cascade)
- [4: How is Windsurf related to Visual Studio Code?](#4-how-is-windsurf-related-to-visual-studio-code)
- [5: How do you install Windsurf?](#5-how-do-you-install-windsurf)
- [6: Can you import your VS Code settings into Windsurf?](#6-can-you-import-your-vs-code-settings-into-windsurf)
- [7: What is the Cascade panel?](#7-what-is-the-cascade-panel)
- [8: What is the difference between asking Cascade a question and asking it to make changes?](#8-what-is-the-difference-between-asking-cascade-a-question-and-asking-it-to-make-changes)
- [9: How do you point Cascade at specific files?](#9-how-do-you-point-cascade-at-specific-files)
- [10: What is Tab completion in Windsurf?](#10-what-is-tab-completion-in-windsurf)
- [11: Can Cascade run terminal commands?](#11-can-cascade-run-terminal-commands)
- [12: What does "agentic" mean in the context of Cascade?](#12-what-does-agentic-mean-in-the-context-of-cascade)
- [13: What happens when you accept or reject a proposed change?](#13-what-happens-when-you-accept-or-reject-a-proposed-change)
- [14: How do you undo a change that Cascade made?](#14-how-do-you-undo-a-change-that-cascade-made)
- [15: What is a workspace in Windsurf?](#15-what-is-a-workspace-in-windsurf)
- [16: How do you open a project in Windsurf?](#16-how-do-you-open-a-project-in-windsurf)
- [17: What is the difference between writing code yourself and using Cascade?](#17-what-is-the-difference-between-writing-code-yourself-and-using-cascade)
- [18: Which programming languages does Windsurf support?](#18-which-programming-languages-does-windsurf-support)
- [19: Where do you find extensions for Windsurf?](#19-where-do-you-find-extensions-for-windsurf)
- [20: What is a model picker?](#20-what-is-a-model-picker)
- [21: What is a Cascade memory?](#21-what-is-a-cascade-memory)
- [22: What is a rule in Windsurf?](#22-what-is-a-rule-in-windsurf)
- [23: What is the difference between a memory and a rule?](#23-what-is-the-difference-between-a-memory-and-a-rule)
- [24: What is a workflow in Windsurf?](#24-what-is-a-workflow-in-windsurf)
- [25: What does AGENTS.md do?](#25-what-does-agentsmd-do)
- [26: What is MCP and why does Windsurf support it?](#26-what-is-mcp-and-why-does-windsurf-support-it)
- [27: Where is the MCP configuration file?](#27-where-is-the-mcp-configuration-file)
- [28: Is Windsurf free to use?](#28-is-windsurf-free-to-use)
- [29: What are usage credits or quotas?](#29-what-are-usage-credits-or-quotas)
- [30: Does Windsurf work without an internet connection?](#30-does-windsurf-work-without-an-internet-connection)
- [31: How do you change the AI model you use with Cascade?](#31-how-do-you-change-the-ai-model-you-use-with-cascade)
- [32: How do you start a new Cascade conversation?](#32-how-do-you-start-a-new-cascade-conversation)
- [33: Can you see past Cascade conversations?](#33-can-you-see-past-cascade-conversations)
- [34: What is the Source Control view for?](#34-what-is-the-source-control-view-for)
- [35: Can Windsurf work with Git?](#35-can-windsurf-work-with-git)
- [36: What is a diff view?](#36-what-is-a-diff-view)
- [37: Why should you review changes before accepting them?](#37-why-should-you-review-changes-before-accepting-them)
- [38: What is a hallucination, and how does it apply to Cascade?](#38-what-is-a-hallucination-and-how-does-it-apply-to-cascade)
- [39: What is the difference between Open File and Open Folder?](#39-what-is-the-difference-between-open-file-and-open-folder)
- [40: How do you run tests with Cascade?](#40-how-do-you-run-tests-with-cascade)
- [41: What is the editor terminal in Windsurf?](#41-what-is-the-editor-terminal-in-windsurf)
- [42: What kind of prompts give the best results?](#42-what-kind-of-prompts-give-the-best-results)
- [43: What is context in an AI coding assistant?](#43-what-is-context-in-an-ai-coding-assistant)
- [44: What is a context window?](#44-what-is-a-context-window)
- [45: How can you tell how much context Cascade is using?](#45-how-can-you-tell-how-much-context-cascade-is-using)
- [46: What is the best way to start a new project with Cascade?](#46-what-is-the-best-way-to-start-a-new-project-with-cascade)
- [47: Can Cascade read your whole project?](#47-can-cascade-read-your-whole-project)
- [48: What does it mean to attach a file to a request?](#48-what-does-it-mean-to-attach-a-file-to-a-request)
- [49: Can you paste an image or screenshot into Cascade?](#49-can-you-paste-an-image-or-screenshot-into-cascade)
- [50: What are good habits when you first use Windsurf?](#50-what-are-good-habits-when-you-first-use-windsurf)

### Moderate Questions (51-100)

- [51: How do you write a project rule file?](#51-how-do-you-write-a-project-rule-file)
- [52: What is the difference between a global rule and a workspace rule?](#52-what-is-the-difference-between-a-global-rule-and-a-workspace-rule)
- [53: How do rules get activated?](#53-how-do-rules-get-activated)
- [54: Why should rules be short?](#54-why-should-rules-be-short)
- [55: What belongs in a rule, and what does not?](#55-what-belongs-in-a-rule-and-what-does-not)
- [56: How do workflows differ from rules?](#56-how-do-workflows-differ-from-rules)
- [57: How do you create and run a workflow?](#57-how-do-you-create-and-run-a-workflow)
- [58: How do workflows help a team?](#58-how-do-workflows-help-a-team)
- [59: How do memories differ across machines?](#59-how-do-memories-differ-across-machines)
- [60: How do you review or delete memories?](#60-how-do-you-review-or-delete-memories)
- [61: How do you add an MCP server to Windsurf?](#61-how-do-you-add-an-mcp-server-to-windsurf)
- [62: What is a stdio MCP server?](#62-what-is-a-stdio-mcp-server)
- [63: Why should you be careful about which MCP servers you add?](#63-why-should-you-be-careful-about-which-mcp-servers-you-add)
- [64: How do you give an MCP server credentials?](#64-how-do-you-give-an-mcp-server-credentials)
- [65: How do you check that an MCP server is working?](#65-how-do-you-check-that-an-mcp-server-is-working)
- [66: What is the difference between ignoring files and excluding them from context?](#66-what-is-the-difference-between-ignoring-files-and-excluding-them-from-context)
- [67: Why do large monorepos need extra care with Cascade?](#67-why-do-large-monorepos-need-extra-care-with-cascade)
- [68: How do you write a good prompt for a bug fix?](#68-how-do-you-write-a-good-prompt-for-a-bug-fix)
- [69: How do you use Cascade to write tests?](#69-how-do-you-use-cascade-to-write-tests)
- [70: How do you use Cascade for a refactor?](#70-how-do-you-use-cascade-for-a-refactor)
- [71: How do you handle terminal command approvals?](#71-how-do-you-handle-terminal-command-approvals)
- [72: How do you use Cascade to debug a failing build?](#72-how-do-you-use-cascade-to-debug-a-failing-build)
- [73: Can Cascade help you read unfamiliar code?](#73-can-cascade-help-you-read-unfamiliar-code)
- [74: What is the best way to use Cascade for code review?](#74-what-is-the-best-way-to-use-cascade-for-code-review)
- [75: How do you keep AI-generated code consistent with your style?](#75-how-do-you-keep-ai-generated-code-consistent-with-your-style)
- [76: What should you do if Cascade keeps repeating the same mistake?](#76-what-should-you-do-if-cascade-keeps-repeating-the-same-mistake)
- [77: What is the trade-off between a fast model and a large model?](#77-what-is-the-trade-off-between-a-fast-model-and-a-large-model)
- [78: How do you use Cascade with a Git branch workflow?](#78-how-do-you-use-cascade-with-a-git-branch-workflow)
- [79: What are Git worktrees in Windsurf?](#79-what-are-git-worktrees-in-windsurf)
- [80: How do you run several Cascade tasks at the same time safely?](#80-how-do-you-run-several-cascade-tasks-at-the-same-time-safely)
- [81: How do you share Windsurf setup with a team?](#81-how-do-you-share-windsurf-setup-with-a-team)
- [82: What is a good way to keep secrets out of prompts?](#82-what-is-a-good-way-to-keep-secrets-out-of-prompts)
- [83: Does Windsurf send your code to the cloud?](#83-does-windsurf-send-your-code-to-the-cloud)
- [84: How do you handle sensitive or regulated code with Windsurf?](#84-how-do-you-handle-sensitive-or-regulated-code-with-windsurf)
- [85: What is an ignore file for AI tools?](#85-what-is-an-ignore-file-for-ai-tools)
- [86: How do you use Cascade to migrate code between frameworks?](#86-how-do-you-use-cascade-to-migrate-code-between-frameworks)
- [87: How do you check that generated code uses current APIs?](#87-how-do-you-check-that-generated-code-uses-current-apis)
- [88: What is a good way to document a feature with Cascade?](#88-what-is-a-good-way-to-document-a-feature-with-cascade)
- [89: How do you use Cascade for database schema changes?](#89-how-do-you-use-cascade-for-database-schema-changes)
- [90: How do you use Cascade with Docker?](#90-how-do-you-use-cascade-with-docker)
- [91: How do you use Cascade with an API you own?](#91-how-do-you-use-cascade-with-an-api-you-own)
- [92: How do you make Cascade explain its changes?](#92-how-do-you-make-cascade-explain-its-changes)
- [93: How do you recover when Cascade changes too much?](#93-how-do-you-recover-when-cascade-changes-too-much)
- [94: What is a good way to split a large feature into Cascade tasks?](#94-what-is-a-good-way-to-split-a-large-feature-into-cascade-tasks)
- [95: How do you use Windsurf with a team code review process?](#95-how-do-you-use-windsurf-with-a-team-code-review-process)
- [96: What is the risk of blindly accepting all changes?](#96-what-is-the-risk-of-blindly-accepting-all-changes)
- [97: How do you handle merge conflicts that Cascade creates?](#97-how-do-you-handle-merge-conflicts-that-cascade-creates)
- [98: What is a good way to compare Windsurf and another AI editor?](#98-what-is-a-good-way-to-compare-windsurf-and-another-ai-editor)
- [99: What should you check when Cascade gives an answer that seems outdated?](#99-what-should-you-check-when-cascade-gives-an-answer-that-seems-outdated)
- [100: How do you keep your Windsurf setup maintainable over time?](#100-how-do-you-keep-your-windsurf-setup-maintainable-over-time)

### Advanced Questions (101-150)

- [101: How is Windsurf built internally?](#101-how-is-windsurf-built-internally)
- [102: What runs locally and what runs in the cloud?](#102-what-runs-locally-and-what-runs-in-the-cloud)
- [103: How does Cascade decide which files to read?](#103-how-does-cascade-decide-which-files-to-read)
- [104: What is an agent loop?](#104-what-is-an-agent-loop)
- [105: How do tool calls get validated?](#105-how-do-tool-calls-get-validated)
- [106: How do you think about prompt injection in Cascade?](#106-how-do-you-think-about-prompt-injection-in-cascade)
- [107: What are the main security risks of terminal access?](#107-what-are-the-main-security-risks-of-terminal-access)
- [108: How do MCP servers change the threat model?](#108-how-do-mcp-servers-change-the-threat-model)
- [109: What is the risk of tool descriptions from MCP servers?](#109-what-is-the-risk-of-tool-descriptions-from-mcp-servers)
- [110: How should you design an MCP server for use with Windsurf?](#110-how-should-you-design-an-mcp-server-for-use-with-windsurf)
- [111: How do you handle rate limits in long agent tasks?](#111-how-do-you-handle-rate-limits-in-long-agent-tasks)
- [112: How do you measure whether Cascade is saving time?](#112-how-do-you-measure-whether-cascade-is-saving-time)
- [113: What is the cost of a long context?](#113-what-is-the-cost-of-a-long-context)
- [114: How do you use memories and rules without making context bloated?](#114-how-do-you-use-memories-and-rules-without-making-context-bloated)
- [115: How do you approach a very large legacy codebase with Cascade?](#115-how-do-you-approach-a-very-large-legacy-codebase-with-cascade)
- [116: How does Cascade handle files that are too large to read at once?](#116-how-does-cascade-handle-files-that-are-too-large-to-read-at-once)
- [117: What is the trade-off between letting the agent act and asking it to propose?](#117-what-is-the-trade-off-between-letting-the-agent-act-and-asking-it-to-propose)
- [118: How do you evaluate an AI editor's output quality?](#118-how-do-you-evaluate-an-ai-editors-output-quality)
- [119: How do you set up auditing for agent activity?](#119-how-do-you-set-up-auditing-for-agent-activity)
- [120: What is the role of enterprise admin controls?](#120-what-is-the-role-of-enterprise-admin-controls)
- [121: How does single sign-on fit into a Windsurf rollout?](#121-how-does-single-sign-on-fit-into-a-windsurf-rollout)
- [122: What should a security team ask before approving Windsurf?](#122-what-should-a-security-team-ask-before-approving-windsurf)
- [123: How do you design a safe rollout across a large engineering team?](#123-how-do-you-design-a-safe-rollout-across-a-large-engineering-team)
- [124: How do you handle the agent making a destructive change in a shared repo?](#124-how-do-you-handle-the-agent-making-a-destructive-change-in-a-shared-repo)
- [125: How do you protect secrets from an agent that reads your whole repo?](#125-how-do-you-protect-secrets-from-an-agent-that-reads-your-whole-repo)
- [126: What is the difference between a workspace index and an MCP search server?](#126-what-is-the-difference-between-a-workspace-index-and-an-mcp-search-server)
- [127: How would you debug a case where Cascade gives different answers for the same prompt?](#127-how-would-you-debug-a-case-where-cascade-gives-different-answers-for-the-same-prompt)
- [128: How do you debug a slow Cascade response?](#128-how-do-you-debug-a-slow-cascade-response)
- [129: How do you debug an MCP server that hangs during a tool call?](#129-how-do-you-debug-an-mcp-server-that-hangs-during-a-tool-call)
- [130: How would you write a simple stdio MCP server in Node.js?](#130-how-would-you-write-a-simple-stdio-mcp-server-in-nodejs)
- [131: What is the risk of an MCP server that writes to a database?](#131-what-is-the-risk-of-an-mcp-server-that-writes-to-a-database)
- [132: How do you design rules that survive model upgrades?](#132-how-do-you-design-rules-that-survive-model-upgrades)
- [133: How do you use Cascade with feature flags?](#133-how-do-you-use-cascade-with-feature-flags)
- [134: How do you use Cascade for performance work?](#134-how-do-you-use-cascade-for-performance-work)
- [135: How do you handle accessibility checks with Cascade?](#135-how-do-you-handle-accessibility-checks-with-cascade)
- [136: How would you design a team policy for terminal commands?](#136-how-would-you-design-a-team-policy-for-terminal-commands)
- [137: What are the risks of relying on a single model vendor for agent work?](#137-what-are-the-risks-of-relying-on-a-single-model-vendor-for-agent-work)
- [138: How do you keep an agent's changes reproducible?](#138-how-do-you-keep-an-agents-changes-reproducible)
- [139: How do you handle license checks for code the agent generates?](#139-how-do-you-handle-license-checks-for-code-the-agent-generates)
- [140: How do you structure a shared AGENTS.md for a monorepo?](#140-how-do-you-structure-a-shared-agentsmd-for-a-monorepo)
- [141: What is a good way to test a workflow file before the team uses it?](#141-what-is-a-good-way-to-test-a-workflow-file-before-the-team-uses-it)
- [142: How do you handle agent output that is correct but hard to maintain?](#142-how-do-you-handle-agent-output-that-is-correct-but-hard-to-maintain)
- [143: How would you explain the trade-offs of using an AI editor to a skeptical manager?](#143-how-would-you-explain-the-trade-offs-of-using-an-ai-editor-to-a-skeptical-manager)
- [144: How do you handle a stale memory that keeps biasing Cascade?](#144-how-do-you-handle-a-stale-memory-that-keeps-biasing-cascade)
- [145: How does Windsurf handle multiple open editor windows?](#145-how-does-windsurf-handle-multiple-open-editor-windows)
- [146: What should you do when the agent misses an edge case the tests did not cover?](#146-what-should-you-do-when-the-agent-misses-an-edge-case-the-tests-did-not-cover)
- [147: How would you design an incident process for a bad agent change that reached production?](#147-how-would-you-design-an-incident-process-for-a-bad-agent-change-that-reached-production)
- [148: What is the role of the human reviewer when agents write most of the code?](#148-what-is-the-role-of-the-human-reviewer-when-agents-write-most-of-the-code)
- [149: How do you plan the long-term maintenance of an agent-heavy codebase?](#149-how-do-you-plan-the-long-term-maintenance-of-an-agent-heavy-codebase)
- [150: What would you check first when joining a team that already uses Windsurf heavily?](#150-what-would-you-check-first-when-joining-a-team-that-already-uses-windsurf-heavily)

---

# Easy Questions (1-50)

## 1: What is Windsurf?

Windsurf is an AI code editor. It is a desktop app based on VS Code, so most VS Code habits, extensions and themes carry over. It adds AI features on top, the main one being the Cascade agent that can read your project, answer questions and edit files.

## 2: Who makes Windsurf?

Windsurf was built by the team at Codeium, which first became known for its free AI coding assistant. Cognition, the company behind the Devin AI software engineer, later acquired the Windsurf business. Check the current company pages for the latest ownership and product naming, since these have changed.

## 3: What is Cascade?

Cascade is the AI agent inside Windsurf. You talk to it in a side panel, and it can search your codebase, read files, propose edits, run terminal commands and iterate on errors. It works in a loop of thinking, using tools and checking results until it finishes the task you gave it.

## 4: How is Windsurf related to Visual Studio Code?

Windsurf is a fork of Visual Studio Code. The editing core, keyboard model, command palette and extension host come from VS Code, so the interface feels familiar. The AI parts, such as Cascade and Tab completion, are added by Windsurf.

## 5: How do you install Windsurf?

Download the installer from the official Windsurf website. Installers exist for macOS, Windows and Linux. After you install and sign in, you can open a folder as a project and start using Cascade.

## 6: Can you import your VS Code settings into Windsurf?

Yes. During first-run setup Windsurf offers to import settings, keybindings and extensions from an existing VS Code install. You can also change these later in the editor settings.

## 7: What is the Cascade panel?

The Cascade panel is the chat-style side panel where you give instructions to the agent. It shows the conversation, the steps Cascade takes, file changes it proposes and command output. You can open a new conversation or switch between past ones from the same panel.

## 8: What is the difference between asking Cascade a question and asking it to make changes?

A question only needs an answer, such as "what does this function do?". A change request asks Cascade to edit files, and it then shows you proposed edits to accept or reject. Being clear about which one you want helps the agent avoid unwanted edits.

## 9: How do you point Cascade at specific files?

You can mention files, folders and other context with the @ symbol in the input box. This tells Cascade to focus on that item instead of searching the whole project. Explicit context usually gives faster and more accurate answers than a vague prompt.

## 10: What is Tab completion in Windsurf?

Tab completion suggests code as you type, based on the code around your cursor and your recent edits. You accept a suggestion with the Tab key. It is separate from Cascade, which handles longer tasks in the side panel.

## 11: Can Cascade run terminal commands?

Yes. Cascade can propose a shell command, such as running tests or installing a package. By default you are asked to approve a command before it runs, and you can review its output in the panel.

## 12: What does "agentic" mean in the context of Cascade?

Agentic means the assistant can plan and take several actions to reach a goal, not just return one reply. Cascade can search files, read results, edit code and run tools in sequence. You still review its work and decide what to keep.

## 13: What happens when you accept or reject a proposed change?

Accepting a change writes the proposed edit into your file. Rejecting it leaves the file as it was. Reviewing each diff before you accept it is the safest habit, especially for large edits.

## 14: How do you undo a change that Cascade made?

Use the rejection or revert controls in the Cascade panel for changes that are still pending or were recently made. For anything already saved, use the editor's undo, local file history or Git to go back. Committing your work before a big Cascade task makes this simpler.

## 15: What is a workspace in Windsurf?

A workspace is the folder or project you have open in the editor. Cascade builds its understanding of the code from that workspace, and workspace-level rules and memories are tied to it. Open the project root, not a single file, so Cascade sees the full structure.

## 16: How do you open a project in Windsurf?

Use the File menu to open a folder, or open a folder from the command line with the windsurf command if it is installed on your PATH. Windsurf treats that folder as the workspace. Opening the right root folder matters for search and for project-level rules.

## 17: What is the difference between writing code yourself and using Cascade?

When you write code yourself you control each keystroke, and Tab completion helps with small pieces. Cascade is better for larger tasks, such as a new feature across several files or a bug that needs investigation. Most people use both in the same session.

## 18: Which programming languages does Windsurf support?

Windsurf works with most languages through its editor features, syntax highlighting and language servers. Language support depends on the extensions you install and on what the AI model knows. Common web languages such as JavaScript, TypeScript, Python, HTML and CSS work well.

## 19: Where do you find extensions for Windsurf?

Windsurf uses the Open VSX registry as its extension source, so you install extensions from the extensions view inside the editor. Some extensions from the Microsoft VS Code Marketplace are not available there. Check that an extension you need is listed before you plan around it.

## 20: What is a model picker?

The model picker is the menu where you choose which AI model answers your Cascade requests. Different models vary in speed, cost and quality. Your plan decides which models you can use.

## 21: What is a Cascade memory?

A memory is something Cascade saves from earlier work so it can use it later, such as a project convention or a setup detail. Cascade can create memories on its own, and you can also ask it to remember a fact. Memories are kept for the workspace they came from.

## 22: What is a rule in Windsurf?

A rule is an instruction file you write yourself. It tells Cascade how to behave, such as which test framework to use or which style to follow. Rules are loaded into the conversation, so they shape every answer that falls under them.

## 23: What is the difference between a memory and a rule?

A rule is written by you and stays the same until you change it. A memory is saved by Cascade from earlier work and can be updated or removed. Use rules for standards you always want followed and memories for facts Cascade picked up along the way.

## 24: What is a workflow in Windsurf?

A workflow is a saved set of steps for a task you repeat, such as creating a pull request or adding a new API route. You run it by typing a slash command with the workflow name. Workflows keep repeated work consistent across the team.

## 25: What does AGENTS.md do?

AGENTS.md is a plain Markdown file in the project root that gives coding agents instructions about the codebase, such as build steps and conventions. Windsurf reads it as project guidance. Because it is in the repo, the whole team gets the same instructions.

## 26: What is MCP and why does Windsurf support it?

MCP stands for Model Context Protocol. It is an open standard that lets an AI tool connect to outside services, such as a database, an issue tracker or a documentation server. Windsurf supports MCP so Cascade can use those tools during a task.

## 27: Where is the MCP configuration file?

Windsurf reads MCP server definitions from a JSON file in your user folder, under the .codeium/windsurf directory, named mcp_config.json. You can also add servers from the MCP settings panel in the app. Restart or refresh the servers after you change the file.

## 28: Is Windsurf free to use?

Windsurf offers a free plan with limited AI usage. Paid plans give more usage and access to more models. Pricing and limits change over time, so check the pricing page before you advise anyone on cost.

## 29: What are usage credits or quotas?

Each plan includes a usage allowance for AI requests, and heavier requests can use more of it. When you run out, Cascade may stop or ask you to upgrade or wait for the next period. The exact rules depend on your plan and the model you choose.

## 30: Does Windsurf work without an internet connection?

No, not for the main AI features. Cascade and Tab completion call cloud models, so you need a connection to use them. You can still edit files, use Git and run local tools without it.

## 31: How do you change the AI model you use with Cascade?

Open the model selector near the Cascade input and pick a model from the list. The list depends on your plan and what Windsurf offers at the time. Some models are better at long agent tasks, while others are faster for small questions.

## 32: How do you start a new Cascade conversation?

Use the new conversation control in the Cascade panel. Starting fresh gives the agent a clean context, which helps when the old chat has drifted off topic. Your earlier conversations stay in the history list.

## 33: Can you see past Cascade conversations?

Yes. The Cascade panel keeps a history of earlier conversations for the workspace. You can open one to read what was done or continue from it, although very long old threads can make responses slower.

## 34: What is the Source Control view for?

The Source Control view shows which files changed, lets you stage and commit, and displays diffs. It works the same as in VS Code. Use it to review Cascade's changes in Git terms before you commit them.

## 35: Can Windsurf work with Git?

Yes. Windsurf includes the usual Git features from VS Code, and Cascade can run git commands in the terminal when you ask it to. Commit or stash your work before a large Cascade task so you can compare the result easily.

## 36: What is a diff view?

A diff view shows the old and new version of a file side by side or inline, with added and removed lines marked. Cascade uses diffs to show proposed edits. Reading the diff is the main way to check what the agent changed.

## 37: Why should you review changes before accepting them?

AI agents can misread a request, miss a file or add code that breaks an existing feature. Reviewing the diff lets you catch wrong logic, unused code and changes you did not ask for. Running the tests after accepting is the second check.

## 38: What is a hallucination, and how does it apply to Cascade?

A hallucination is an answer that sounds right but is false. Cascade may invent a function name, a config option or a library API. Verify names against your code and the official docs before you trust them.

## 39: What is the difference between Open File and Open Folder?

Open File loads one file into the editor without a project context. Open Folder loads a whole project as the workspace. Cascade works best with a folder, because it needs the project structure to search and understand the code.

## 40: How do you run tests with Cascade?

Ask Cascade to run your test command, such as npm test, and then have it read the failures. It uses the terminal to run the command and shows you the output. You approve the command if the setting asks for it.

## 41: What is the editor terminal in Windsurf?

It is the built-in terminal panel from VS Code. You can run any shell command there yourself. Commands that Cascade runs appear in a terminal too, so you can watch them.

## 42: What kind of prompts give the best results?

Clear prompts name the goal, the files involved, the expected behavior and any constraints. For example, "Add input validation to the signup form in src/forms/signup.js and add a unit test" is better than "fix the form". Short, specific prompts tend to work well.

## 43: What is context in an AI coding assistant?

Context is the information the model sees when it answers, such as your prompt, open files, rules, memories and tool results. The model can only use what is in its context window. Good context leads to better answers.

## 44: What is a context window?

A context window is the maximum amount of text a model can read in one request. Long chats and large files use up that space. When the window fills up, older information may be dropped, so long tasks may need a fresh conversation.

## 45: How can you tell how much context Cascade is using?

Newer versions of Windsurf show an indicator of how much of the context window is in use. Check the Cascade panel for it. When the bar is nearly full, start a new conversation or narrow the context.

## 46: What is the best way to start a new project with Cascade?

Create the folder, add a README, initialize Git and write a short rules or AGENTS.md file with your stack and standards. Then ask Cascade to scaffold one small piece at a time. Testing each step keeps mistakes small.

## 47: Can Cascade read your whole project?

Cascade searches and reads the project with its own tools, so it does not load every file at once. For large projects it finds relevant files by search and by the paths you mention. Mentioning the right files directly gives better results.

## 48: What does it mean to attach a file to a request?

Attaching a file puts its contents into the request so the model reads it in full. This is useful for a spec or an error log that lives outside the project. Keep attached files short to save context.

## 49: Can you paste an image or screenshot into Cascade?

Recent versions support image input for some models, so you can share a screenshot of a UI bug or a design. Check that the model you picked accepts images. The agent uses the image as context, not as a pixel-perfect spec.

## 50: What are good habits when you first use Windsurf?

Open a real project folder, commit your work first, review every diff and run the tests after each change. Write a short rules file for your project and keep prompts specific. These habits catch most early problems.

# Moderate Questions (51-100)

## 51: How do you write a project rule file?

Create a Markdown file in the workspace rules folder, which is .windsurf/rules in the classic layout. Write each rule as a short instruction, such as the test runner, the naming style or what not to touch. Newer versions may use a different rules folder, so check the docs for your version.

## 52: What is the difference between a global rule and a workspace rule?

A global rule applies to every project you open. A workspace rule applies only to the project it lives in and is usually committed to the repo. Put personal habits in global rules and team standards in workspace rules.

## 53: How do rules get activated?

Some rules always apply. Others are activated by a glob pattern, such as all files in src/api, or by a short natural language description that Cascade matches against the task. Scoping rules this way keeps the context small.

## 54: Why should rules be short?

Rules use up context in every request they apply to. Long, vague rules dilute the instructions that matter. A few clear sentences per rule usually work better than a long style guide pasted in.

## 55: What belongs in a rule, and what does not?

Put stable standards in a rule, such as the package manager, the lint command or the folder layout. Leave out one-time tasks and anything that changes often, since those belong in the prompt. Secrets and credentials should never go in a rule file.

## 56: How do workflows differ from rules?

A rule is always or conditionally included in the context and shapes behavior. A workflow runs only when you call it, and it describes a sequence of steps for one task. Rules describe how to work, while workflows describe what to do.

## 57: How do you create and run a workflow?

Create a Markdown file for the workflow in the workflows folder of the project, with clear numbered steps. Then type a slash command with the file name in the Cascade input to run it. Keep each workflow focused on one repeatable task.

## 58: How do workflows help a team?

Workflows store a team's repeated process in the repo, so everyone runs the same steps. A workflow for release notes or a database migration removes guesswork and reduces mistakes. Review workflow files in pull requests like any other code.

## 59: How do memories differ across machines?

Memories created by Cascade are stored locally for the workspace on that machine. A teammate on another machine does not see them. For shared facts, write a rule or an AGENTS.md entry and commit it.

## 60: How do you review or delete memories?

Open the customizations area of the Cascade panel to see saved memories and rules. You can edit or delete entries there. Clean out old memories that describe code you have since removed.

## 61: How do you add an MCP server to Windsurf?

Open the MCP configuration and add an entry under the mcpServers key. Give the server a name, the command used to start it and any arguments. Here is an example that starts a local server with npx:

```json
{
  "mcpServers": {
    "docs": {
      "command": "npx",
      "args": ["-y", "@example/docs-mcp-server"]
    }
  }
}
```

The package name above is a placeholder. Use a real package from the server's own docs.

## 62: What is a stdio MCP server?

A stdio server runs as a local process and talks to Windsurf over standard input and output. It is the most common kind for local tools. The command and args fields in the config start it.

## 63: Why should you be careful about which MCP servers you add?

An MCP server can read data and call actions on your behalf, such as sending requests to a service. A badly written or malicious server can leak secrets or run unwanted actions. Only add servers from sources you trust, and give them the least access they need.

## 64: How do you give an MCP server credentials?

Pass API keys through environment variables in the server config, not as literal values in a file you commit. Use a local, untracked settings file or your OS keychain where possible. Rotate keys if they were ever committed.

## 65: How do you check that an MCP server is working?

Look at the MCP panel for the server status and any error messages. Then ask Cascade to use one of the server's tools with a simple request. If the tool does not appear, check the command path and the JSON syntax.

## 66: What is the difference between ignoring files and excluding them from context?

Ignoring a file usually keeps it out of search and indexing. Excluding it from context keeps Cascade from reading it in a request. Generated folders, build output and large data files are common things to exclude.

## 67: Why do large monorepos need extra care with Cascade?

Big repos contain many packages and a lot of unrelated code. Cascade may search the wrong package or read too much at once. Open the specific package folder as the workspace, or name the package in your prompt.

## 68: How do you write a good prompt for a bug fix?

Give the error message, the steps to reproduce, the expected result and the file where you think the bug is. Ask Cascade to explain the cause first, then fix it, and to add a test. Checking the explanation before the fix catches wrong guesses early.

## 69: How do you use Cascade to write tests?

Name the file or function under test and the test framework, such as Jest or Vitest. Ask for cases for normal input, edge cases and errors. Run the tests yourself, because a generated test can pass for the wrong reason.

## 70: How do you use Cascade for a refactor?

Describe the goal, such as moving a helper into a shared module, and set limits, such as "keep the public API the same". Ask for a short plan first. Run the tests after each step and review the diffs.

## 71: How do you handle terminal command approvals?

Read each command before you approve it, especially commands that delete files, change git history or install packages. Approving a command in a trusted project is fine, but treat unknown commands with care. Tighten the approval setting if you run in a shared or sensitive environment.

## 72: How do you use Cascade to debug a failing build?

Paste the build log or let Cascade run the build command itself. Ask it to find the first real error, not the cascade of follow-on errors. Then ask for the smallest fix and rerun the build.

## 73: Can Cascade help you read unfamiliar code?

Yes. Ask it to map the modules, explain the data flow of one feature or list where a function is called. For a large codebase, ask for one area at a time to keep the answers accurate.

## 74: What is the best way to use Cascade for code review?

Ask Cascade to review a diff for bugs, missing tests and unclear naming, and to list problems in order of severity. Treat its feedback as a checklist, not a final verdict. A human reviewer still owns the decision.

## 75: How do you keep AI-generated code consistent with your style?

Put the style rules in a workspace rule or in AGENTS.md, and point Cascade at an existing file as an example. Run your linter and formatter after each change. Consistent tooling catches most style drift.

## 76: What should you do if Cascade keeps repeating the same mistake?

Stop and check the context. Often a stale memory or a conflicting rule causes it. Clear the wrong memory, fix the rule, or start a new conversation with a clearer prompt.

## 77: What is the trade-off between a fast model and a large model?

Smaller models answer quickly and cost less, which suits small edits and quick questions. Larger models reason better across many files, which suits hard bugs and design work. Pick the model by the task, not by habit.

## 78: How do you use Cascade with a Git branch workflow?

Create a feature branch first, then ask Cascade to make the change on that branch. Review the diff, run the tests and commit in small steps. This keeps the main branch clean and makes rollback easy.

## 79: What are Git worktrees in Windsurf?

Git worktrees let you check out several branches in separate folders at once. Recent Windsurf releases added support for running separate agent tasks in their own worktrees, so changes do not collide. Check the current release notes for the exact setup steps.

## 80: How do you run several Cascade tasks at the same time safely?

Give each task its own branch or worktree, so the edits do not touch the same files. Keep the prompts focused on separate areas of the codebase. Merge the results one at a time and run the tests after each merge.

## 81: How do you share Windsurf setup with a team?

Commit the workspace rules, workflows, AGENTS.md and a sample MCP config with placeholder values. Put personal settings and secrets in local files that are not committed. Document the setup in the project README.

## 82: What is a good way to keep secrets out of prompts?

Do not paste API keys, passwords or private customer data into a Cascade prompt. Use environment variables and point Cascade at the variable name instead of the value. Rotate any key that was shared in a chat by accident.

## 83: Does Windsurf send your code to the cloud?

Cascade and Tab completion send relevant code to the model provider to produce answers, so the code leaves your machine in those cases. Check the current privacy policy and your plan's data settings for retention and training terms. Teams with strict rules should confirm these terms before they use it on private code.

## 84: How do you handle sensitive or regulated code with Windsurf?

Check the data retention and privacy controls for your plan, and whether your organization allows cloud AI tools on that code. Use team or enterprise settings where they are offered. Keep the most sensitive repos out of the agent scope when policy requires it.

## 85: What is an ignore file for AI tools?

An ignore file lists paths the AI tool should skip, such as .env files, secrets folders and large generated data. Windsurf supports ignore rules so these files are kept out of context. Confirm the exact file name in the current docs before you rely on it.

## 86: How do you use Cascade to migrate code between frameworks?

Start with a small module and ask Cascade for a plan that maps old APIs to new ones. Migrate one file at a time, and run the tests after each file. Keep a checklist of patterns the agent got wrong so you can add them to a rule.

## 87: How do you check that generated code uses current APIs?

Check the library version in package.json or the lockfile and compare the API against the official docs for that version. Ask Cascade to cite the docs it used, then verify the citation yourself. Do not trust a method name just because it looks right.

## 88: What is a good way to document a feature with Cascade?

Ask Cascade to draft docs from the actual code, not from memory. Give it the file list and the public API you want covered. Review the draft for accuracy, since the agent can describe options that do not exist.

## 89: How do you use Cascade for database schema changes?

Describe the change and the database engine, then ask for a migration file and a rollback. Review the SQL carefully and test it on a copy of the data. Never let an agent run a destructive migration on production without a human check.

## 90: How do you use Cascade with Docker?

Ask it to write or update a Dockerfile and a compose file for the stack you have. Build the image yourself and check the logs. Keep secrets out of the image and out of the build arguments.

## 91: How do you use Cascade with an API you own?

Point it at the route handlers and the schema or OpenAPI file. Ask for changes that keep the contract the same, or list the breaking changes it finds. Test the endpoints with a real request after the edit.

## 92: How do you make Cascade explain its changes?

Ask it for a summary that lists the files changed, the reason for each change and the tests you should run. Reading that summary alongside the diff speeds up review. If the summary and diff disagree, trust the diff.

## 93: How do you recover when Cascade changes too much?

Reject the proposed changes, or revert them with Git. Restate the task with a narrower scope and name the files it may touch. Ask it to make the smallest change that fixes the bug.

## 94: What is a good way to split a large feature into Cascade tasks?

Break the feature into steps such as the data model, the API, the UI and the tests. Run each step in its own conversation with its own goal. Check each step before you start the next one.

## 95: How do you use Windsurf with a team code review process?

Keep Cascade's changes in normal pull requests, with the agent's summary in the description. Reviewers check the diff and the tests the same way they would for a human author. Note in the PR which parts were generated, so reviewers know where to look harder.

## 96: What is the risk of blindly accepting all changes?

Blind acceptance can add bugs, unused imports, removed error handling or changes to unrelated files. These issues may pass the editor but fail in production. Accept changes in small groups and check each group.

## 97: How do you handle merge conflicts that Cascade creates?

Ask Cascade to explain each conflict and the intent of both sides before it resolves anything. Review the final file yourself, especially around shared logic. Run the tests after the merge.

## 98: What is a good way to compare Windsurf and another AI editor?

Pick two or three real tasks from your work, such as a bug fix, a test and a refactor. Run each task in each tool with the same prompt and count the number of fixes you had to make. Compare cost, speed and how often the diffs were correct.

## 99: What should you check when Cascade gives an answer that seems outdated?

Check the version of the library in your project, since the model may know an older API. Look at the official docs for your version and point Cascade at them. Add a rule that says which version to target.

## 100: How do you keep your Windsurf setup maintainable over time?

Review your rules, workflows and memories every few months, and delete the ones that no longer match the project. Keep the AGENTS.md file in sync with the build steps. Treat the setup files like code, with reviews and history.

# Advanced Questions (101-150)

## 101: How is Windsurf built internally?

Windsurf is an Electron desktop app based on the VS Code codebase. The UI and extension host come from VS Code, and Windsurf adds its own panels, model services and agent runtime. The agent talks to a backend that runs the language models, so most AI work happens off the machine.

## 102: What runs locally and what runs in the cloud?

Editing, file access, Git and the terminal run locally. Model inference and some agent planning run on remote servers. Tool calls such as reading a file or running a command happen on your machine and send results back to the model.

## 103: How does Cascade decide which files to read?

Cascade combines search, file listing and your explicit mentions to build context. It starts with a narrow set of likely files, reads them, and expands the search when the results point elsewhere. The exact retrieval method is internal and may change between releases.

## 104: What is an agent loop?

An agent loop is a cycle where the model picks a tool, the client runs it, and the result goes back to the model until the model decides it is done. Cascade runs this loop for each task. Limits on steps and time stop runaway loops.

## 105: How do tool calls get validated?

The client checks the arguments of each tool call against a schema before it runs. Invalid calls are returned to the model as errors so it can retry. Validation keeps a malformed call from reaching the file system or the shell.

## 106: How do you think about prompt injection in Cascade?

Any text the agent reads, such as a web page, an issue comment or a dependency README, can contain instructions meant to hijack it. Treat tool output as untrusted data. Require approval for risky actions and avoid giving the agent access to secrets it does not need.

## 107: What are the main security risks of terminal access?

Commands can delete files, exfiltrate data over the network or install malicious packages. A model can also run a command it misunderstood. Limit terminal approval, run the agent in a sandboxed environment for sensitive work and review commands before they run.

## 108: How do MCP servers change the threat model?

Each MCP server adds a new set of actions and a new source of text that can influence the agent. A compromised server can return malicious instructions or use credentials it was given. Scope each server to a single purpose and audit its tool list.

## 109: What is the risk of tool descriptions from MCP servers?

A server describes its tools in text that the model reads, so a hostile description can change agent behavior. This is sometimes called tool poisoning. Review the descriptions of any third-party server before you connect it.

## 110: How should you design an MCP server for use with Windsurf?

Keep each tool narrow, with clear names and a precise input schema. Return only the data the task needs and never return secrets. Log tool calls and use least-privilege credentials for every backend the server talks to.

## 111: How do you handle rate limits in long agent tasks?

Break big tasks into steps that fit within your plan's usage and the model's limits. Pick a faster model for simple steps. When a task stalls on limits, wait for the reset or split the work across sessions.

## 112: How do you measure whether Cascade is saving time?

Track cycle time for a set of tasks with and without the agent, along with the number of review rounds and bugs found after merge. Look at the diffs for quality, not just speed. Use the numbers to decide where the agent helps and where it does not.

## 113: What is the cost of a long context?

Long context costs more per request and slows responses. It also makes the model more likely to miss a detail buried in the middle of the input. Keep context focused on the current task.

## 114: How do you use memories and rules without making context bloated?

Keep rules short and scope them with globs. Remove stale memories and avoid duplicating a rule as a memory. Review the active context when a response feels slow or unfocused.

## 115: How do you approach a very large legacy codebase with Cascade?

Map the system first with a few targeted questions, then write a short architecture note that the team agrees on. Scope each task to one module and provide the note as context. Test every change with the existing suite before and after.

## 116: How does Cascade handle files that are too large to read at once?

The agent reads files in parts, using line ranges or searches, rather than loading everything. It can miss content that is far from the search terms. For very large files, name the section you care about.

## 117: What is the trade-off between letting the agent act and asking it to propose?

Letting the agent act is faster but raises the chance of unreviewed changes. Asking it to propose a plan first costs a round trip but keeps you in control. Many teams use proposals for risky areas and direct action for routine edits.

## 118: How do you evaluate an AI editor's output quality?

Build a small set of representative tasks with known good answers and run them regularly. Score the results on correctness, test pass rate and the number of manual fixes. Re-run the set when you change the model or the rules.

## 119: How do you set up auditing for agent activity?

Keep the terminal history and Git commits as the audit trail. Require that agent work lands through reviewed pull requests. For team or enterprise accounts, check the admin and audit features that the plan offers.

## 120: What is the role of enterprise admin controls?

Admins can control which models are available, whether certain features are on, and how data is handled for the organization. They can also manage seats and single sign-on where the plan supports them. Check the current admin docs, since options vary by plan.

## 121: How does single sign-on fit into a Windsurf rollout?

Single sign-on ties Windsurf accounts to your identity provider, so access is removed when an employee leaves. It is usually an enterprise option. Confirm the supported identity providers in the current docs.

## 122: What should a security team ask before approving Windsurf?

They should ask where code and prompts are processed, how long they are retained, whether they are used for training, and which admin controls exist. They should also ask how terminal and MCP access are governed. Get the answers in writing from the vendor.

## 123: How do you design a safe rollout across a large engineering team?

Start with a small group on non-sensitive repos. Publish team rules, workflows and an MCP allowlist. Collect feedback and metrics, then widen access in stages with the same review rules as any tool.

## 124: How do you handle the agent making a destructive change in a shared repo?

Revert the commit or the change through Git, and check whether any other branch picked it up. Look at the agent's terminal history to see the command that caused it. Add a rule or an approval rule that blocks that class of command.

## 125: How do you protect secrets from an agent that reads your whole repo?

Keep secrets in environment variables or a secrets manager, not in tracked files. Use the ignore settings to keep secret files out of context. Scan the repo with a secret scanner in CI as a second layer.

## 126: What is the difference between a workspace index and an MCP search server?

A workspace index is built by the editor from the local project and used for code search. An MCP search server is an external service that the agent calls for other sources, such as a documentation site or a ticket tracker. The index is local and the server is a separate, network-facing service.

## 127: How would you debug a case where Cascade gives different answers for the same prompt?

Repeat the prompt in a fresh conversation to separate stale context from model variance. Compare the context each time, including rules, memories and open files. Pin the model and the rules, then compare again.

## 128: How do you debug a slow Cascade response?

Check the size of the context, the number of open conversations and the model chosen. Look at the network path to the model service and any MCP server that the agent waited on. Remove slow MCP servers from tasks that do not need them.

## 129: How do you debug an MCP server that hangs during a tool call?

Run the server command by hand in a terminal and send it a test request. Check the server logs for an unhandled promise or a blocked network call. Add a timeout in the server so one stuck call does not stall the agent.

## 130: How would you write a simple stdio MCP server in Node.js?

Use the official MCP TypeScript or JavaScript SDK from the modelcontextprotocol organization and follow its current quick start. The server registers tools, each with a name, description and input schema, then connects over the stdio transport. Check the SDK's current API for the exact method names, since they have changed over time.

## 131: What is the risk of an MCP server that writes to a database?

A write tool can change or delete data with a single model-chosen call. Use a read-only database user for most tools and separate tools for writes. Require explicit confirmation or a human approval step for destructive writes.

## 132: How do you design rules that survive model upgrades?

State the intent and the constraints, not the exact model quirks. Keep the rules short and test them after each model change. Remove rules that were only workarounds for an old model.

## 133: How do you use Cascade with feature flags?

Ask the agent to keep new code behind a flag and to add a test for both flag states. Confirm the flag names with your flag service's docs. Plan removal of the flag as a separate task.

## 134: How do you use Cascade for performance work?

Ask for a profile or benchmark first, then a fix that targets the measured hotspot. Require before and after numbers in the summary. Do not accept a speed claim without a benchmark.

## 135: How do you handle accessibility checks with Cascade?

Ask it to check the component for labels, focus order and contrast, then to fix the issues it finds. Run an automated checker and test with a screen reader, since the agent cannot hear the output. Treat the agent's checklist as a starting point.

## 136: How would you design a team policy for terminal commands?

Allow read-only and test commands by default, and require approval for installs, deletes and network calls. Document the policy in AGENTS.md or a workspace rule. Review the policy when the team adds new tools.

## 137: What are the risks of relying on a single model vendor for agent work?

A vendor outage, price change or model retirement can stop your team's work. Keep your rules and workflows model-neutral so you can switch later. Test the setup with a second model before you need it.

## 138: How do you keep an agent's changes reproducible?

Commit each accepted change in a small commit with a clear message. Record the model, the prompt and the rules used, either in the PR or in a note. Reproducing a result later depends on these records.

## 139: How do you handle license checks for code the agent generates?

Run your license scanner on the dependency tree after the agent adds packages. Ask the agent to prefer packages with compatible licenses and list the ones it added. Review any copied code snippets the same way you would review code from a human.

## 140: How do you structure a shared AGENTS.md for a monorepo?

Put the repo-wide rules at the root and add a short AGENTS.md in each package for package-specific rules. The agent reads the closest file for the code it edits. Keep the files short and point to the docs for details.

## 141: What is a good way to test a workflow file before the team uses it?

Run the workflow on a throwaway branch in a sandbox repo. Check each step's output and make sure it stops when a step fails. Ask a teammate to run it cold and report where they got stuck.

## 142: How do you handle agent output that is correct but hard to maintain?

Ask for a rewrite with clearer names, smaller functions and comments that explain why. Require a short design note for anything bigger than a few files. Maintainability is a review criterion, not only a test result.

## 143: How would you explain the trade-offs of using an AI editor to a skeptical manager?

Describe the measured benefits, such as faster boilerplate and test writing, along with the costs, such as review time and security review. Show a small pilot with real numbers. Be open about the cases where the agent did not help.

## 144: How do you handle a stale memory that keeps biasing Cascade?

Find the memory in the customizations view and delete or edit it. Then start a new conversation and check the answer again. If the same fact keeps coming back, convert it into a rule so the whole team sees it.

## 145: How does Windsurf handle multiple open editor windows?

Each window is its own workspace with its own context and conversations. Rules that apply to the folder apply in each window that has that folder open. Keep one window per project to avoid mixing contexts.

## 146: What should you do when the agent misses an edge case the tests did not cover?

Add a failing test for the case, then ask the agent to fix it. Add a rule or workflow step that asks for edge-case tests in that area. Record the miss so the team can see the pattern.

## 147: How would you design an incident process for a bad agent change that reached production?

Roll back the change first, then find the commit and its PR. Write a short review of what the agent did, what the reviewer missed and which rule or check would have caught it. Update the rules, tests or approval settings as the fix.

## 148: What is the role of the human reviewer when agents write most of the code?

The reviewer checks intent, design and risk rather than typing errors. They confirm that the tests cover the behavior and that security and privacy rules hold. The human stays accountable for what ships.

## 149: How do you plan the long-term maintenance of an agent-heavy codebase?

Keep the code clear and tested so future agents and people can work in it. Maintain rules, workflows and AGENTS.md as living docs. Review agent-generated dependencies on a schedule.

## 150: What would you check first when joining a team that already uses Windsurf heavily?

Read the AGENTS.md, the workspace rules and the workflows to learn the team's standards. Check the MCP servers for their scope and credentials, and check the terminal approval policy. Then review a few recent agent PRs to see what good and bad output looks like.
