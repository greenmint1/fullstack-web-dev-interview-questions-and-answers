# Continue.dev Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Continue.dev: 50 easy, 50 moderate and 50 advanced. The answers target the Continue IDE extensions for VS Code and JetBrains, the `config.yaml` format (schema v1), and the `cn` command line tool, which was still in alpha when this was written. Continue changes often, so check the official docs at docs.continue.dev before you rely on a specific setting.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Continue.dev?](#1-what-is-continuedev)
- [2: What does "continuous AI" mean in the context of Continue?](#2-what-does-continuous-ai-mean-in-the-context-of-continue)
- [3: Which editors does Continue support?](#3-which-editors-does-continue-support)
- [4: What is the chat panel used for?](#4-what-is-the-chat-panel-used-for)
- [5: What is tab autocomplete in Continue?](#5-what-is-tab-autocomplete-in-continue)
- [6: What is inline edit mode?](#6-what-is-inline-edit-mode)
- [7: What is Agent mode?](#7-what-is-agent-mode)
- [8: How does Plan mode differ from Agent mode?](#8-how-does-plan-mode-differ-from-agent-mode)
- [9: What is Chat mode in the IDE extension?](#9-what-is-chat-mode-in-the-ide-extension)
- [10: Where does Continue look for its main config file?](#10-where-does-continue-look-for-its-main-config-file)
- [11: What is config.json and why should you not start with it?](#11-what-is-configjson-and-why-should-you-not-start-with-it)
- [12: What does the schema field in config.yaml do?](#12-what-does-the-schema-field-in-configyaml-do)
- [13: What is a model entry in config.yaml?](#13-what-is-a-model-entry-in-configyaml)
- [14: Which model providers does Continue support?](#14-which-model-providers-does-continue-support)
- [15: What is Ollama and why do people use it with Continue?](#15-what-is-ollama-and-why-do-people-use-it-with-continue)
- [16: How should you store API keys used in config.yaml?](#16-how-should-you-store-api-keys-used-in-configyaml)
- [17: What is a context provider?](#17-what-is-a-context-provider)
- [18: What does the @file context provider do?](#18-what-does-the-file-context-provider-do)
- [19: What does the @codebase context provider do?](#19-what-does-the-codebase-context-provider-do)
- [20: What is the @docs provider for?](#20-what-is-the-docs-provider-for)
- [21: What does the @diff provider contain?](#21-what-does-the-diff-provider-contain)
- [22: What does the @folder provider do?](#22-what-does-the-folder-provider-do)
- [23: What is a rule in Continue?](#23-what-is-a-rule-in-continue)
- [24: Where do project rules usually live?](#24-where-do-project-rules-usually-live)
- [25: What is a prompt file in Continue?](#25-what-is-a-prompt-file-in-continue)
- [26: How do you turn a prompt file into a slash command?](#26-how-do-you-turn-a-prompt-file-into-a-slash-command)
- [27: What is the cn command?](#27-what-is-the-cn-command)
- [28: How do you install the cn CLI?](#28-how-do-you-install-the-cn-cli)
- [29: What is the Continue Hub?](#29-what-is-the-continue-hub)
- [30: What is a tool in Agent mode?](#30-what-is-a-tool-in-agent-mode)
- [31: Does the agent ask for approval before it runs commands?](#31-does-the-agent-ask-for-approval-before-it-runs-commands)
- [32: What is the difference between autocomplete and chat?](#32-what-is-the-difference-between-autocomplete-and-chat)
- [33: Why does the context window matter in Continue?](#33-why-does-the-context-window-matter-in-continue)
- [34: What are roles in a model entry?](#34-what-are-roles-in-a-model-entry)
- [35: What is an embedding model used for in Continue?](#35-what-is-an-embedding-model-used-for-in-continue)
- [36: Can Continue work without sending code to a third party?](#36-can-continue-work-without-sending-code-to-a-third-party)
- [37: How do you choose a model for Continue?](#37-how-do-you-choose-a-model-for-continue)
- [38: What is the difference between a global and a project config?](#38-what-is-the-difference-between-a-global-and-a-project-config)
- [39: What does the name field in config.yaml do?](#39-what-does-the-name-field-in-configyaml-do)
- [40: Can Continue run terminal commands?](#40-can-continue-run-terminal-commands)
- [41: What is an MCP server in the context of Continue?](#41-what-is-an-mcp-server-in-the-context-of-continue)
- [42: What is the Continue checks feature?](#42-what-is-the-continue-checks-feature)
- [43: Why might a team pick Continue over a closed AI coding tool?](#43-why-might-a-team-pick-continue-over-a-closed-ai-coding-tool)
- [44: What license is Continue released under?](#44-what-license-is-continue-released-under)
- [45: Where does Continue store its codebase index?](#45-where-does-continue-store-its-codebase-index)
- [46: What does the @problems context provider show?](#46-what-does-the-problems-context-provider-show)
- [47: What do you do after the agent proposes changes?](#47-what-do-you-do-after-the-agent-proposes-changes)
- [48: What is the difference between a rule and a prompt?](#48-what-is-the-difference-between-a-rule-and-a-prompt)
- [49: Why should you write small, focused requests in Continue?](#49-why-should-you-write-small-focused-requests-in-continue)
- [50: How does Continue differ from a plain chat window in a browser?](#50-how-does-continue-differ-from-a-plain-chat-window-in-a-browser)

### Moderate Questions (51-100)

- [51: How do you add a second model to config.yaml?](#51-how-do-you-add-a-second-model-to-configyaml)
- [52: How do you run a local model through Ollama in Continue?](#52-how-do-you-run-a-local-model-through-ollama-in-continue)
- [53: How do you connect Continue to an OpenAI-compatible server?](#53-how-do-you-connect-continue-to-an-openai-compatible-server)
- [54: What is a good way to set up embeddings for codebase search?](#54-what-is-a-good-way-to-set-up-embeddings-for-codebase-search)
- [55: How do you limit what the codebase index covers?](#55-how-do-you-limit-what-the-codebase-index-covers)
- [56: How would you put shared context into every chat?](#56-how-would-you-put-shared-context-into-every-chat)
- [57: What does a project rule file look like?](#57-what-does-a-project-rule-file-look-like)
- [58: How do you make rules apply only to certain files?](#58-how-do-you-make-rules-apply-only-to-certain-files)
- [59: How do you share a prompt file with the whole team?](#59-how-do-you-share-a-prompt-file-with-the-whole-team)
- [60: How do you write a good prompt file?](#60-how-do-you-write-a-good-prompt-file)
- [61: How do you use the cn CLI for a quick one-off task?](#61-how-do-you-use-the-cn-cli-for-a-quick-one-off-task)
- [62: What is the interactive TUI mode of cn?](#62-what-is-the-interactive-tui-mode-of-cn)
- [63: How do you use cn in a git hook?](#63-how-do-you-use-cn-in-a-git-hook)
- [64: What is a check in Continue, and how is it set up?](#64-what-is-a-check-in-continue-and-how-is-it-set-up)
- [65: What should a check file contain?](#65-what-should-a-check-file-contain)
- [66: How do you make a check report only real problems?](#66-how-do-you-make-a-check-report-only-real-problems)
- [67: How do you debug a config that does not load?](#67-how-do-you-debug-a-config-that-does-not-load)
- [68: Why would autocomplete feel slow, and how do you fix it?](#68-why-would-autocomplete-feel-slow-and-how-do-you-fix-it)
- [69: What is fill in the middle, and why does autocomplete need it?](#69-what-is-fill-in-the-middle-and-why-does-autocomplete-need-it)
- [70: How do you keep API costs under control with Continue?](#70-how-do-you-keep-api-costs-under-control-with-continue)
- [71: What is the difference between editing and applying in Continue?](#71-what-is-the-difference-between-editing-and-applying-in-continue)
- [72: How do you use Plan mode before a large refactor?](#72-how-do-you-use-plan-mode-before-a-large-refactor)
- [73: How do you handle agent edits that break the tests?](#73-how-do-you-handle-agent-edits-that-break-the-tests)
- [74: How do you write a useful code review prompt?](#74-how-do-you-write-a-useful-code-review-prompt)
- [75: How does Continue handle workspace trust and file access?](#75-how-does-continue-handle-workspace-trust-and-file-access)
- [76: What should you consider when choosing a hosted provider?](#76-what-should-you-consider-when-choosing-a-hosted-provider)
- [77: How do you set up Continue for a monorepo?](#77-how-do-you-set-up-continue-for-a-monorepo)
- [78: How do you pass terminal output to the model in practice?](#78-how-do-you-pass-terminal-output-to-the-model-in-practice)
- [79: What is the best way to test a new model in Continue?](#79-what-is-the-best-way-to-test-a-new-model-in-continue)
- [80: How do you migrate a config.json file to config.yaml?](#80-how-do-you-migrate-a-configjson-file-to-configyaml)
- [81: How do you handle a model that gives wrong API names?](#81-how-do-you-handle-a-model-that-gives-wrong-api-names)
- [82: How do you keep team members on the same model setup?](#82-how-do-you-keep-team-members-on-the-same-model-setup)
- [83: What is a Hub block?](#83-what-is-a-hub-block)
- [84: How do you give the agent access to an internal API spec?](#84-how-do-you-give-the-agent-access-to-an-internal-api-spec)
- [85: What is the difference between a chat context provider and a config context item?](#85-what-is-the-difference-between-a-chat-context-provider-and-a-config-context-item)
- [86: How would you test a prompt file before you share it?](#86-how-would-you-test-a-prompt-file-before-you-share-it)
- [87: How do you make the agent follow project test commands?](#87-how-do-you-make-the-agent-follow-project-test-commands)
- [88: What does a good check output look like?](#88-what-does-a-good-check-output-look-like)
- [89: How do you use Continue in pull request review without slowing merges?](#89-how-do-you-use-continue-in-pull-request-review-without-slowing-merges)
- [90: When should you use local models with Continue?](#90-when-should-you-use-local-models-with-continue)
- [91: How do you handle long running agent tasks?](#91-how-do-you-handle-long-running-agent-tasks)
- [92: How do you add a custom slash command that runs a shell script?](#92-how-do-you-add-a-custom-slash-command-that-runs-a-shell-script)
- [93: What is the purpose of the description field in a prompt file?](#93-what-is-the-purpose-of-the-description-field-in-a-prompt-file)
- [94: How do you stop Continue from sending a secret file to a model?](#94-how-do-you-stop-continue-from-sending-a-secret-file-to-a-model)
- [95: How do you use the diff provider for a commit message?](#95-how-do-you-use-the-diff-provider-for-a-commit-message)
- [96: What is the risk of giving an agent broad shell access?](#96-what-is-the-risk-of-giving-an-agent-broad-shell-access)
- [97: How do you check whether a rule is working?](#97-how-do-you-check-whether-a-rule-is-working)
- [98: How do you keep context windows small in long chats?](#98-how-do-you-keep-context-windows-small-in-long-chats)
- [99: What is a reasonable process for rolling out Continue to a team?](#99-what-is-a-reasonable-process-for-rolling-out-continue-to-a-team)
- [100: What is the most common mistake developers make with Continue?](#100-what-is-the-most-common-mistake-developers-make-with-continue)

### Advanced Questions (101-150)

- [101: How does Continue find relevant code for a question?](#101-how-does-continue-find-relevant-code-for-a-question)
- [102: Why is retrieval quality the main limit on answer quality?](#102-why-is-retrieval-quality-the-main-limit-on-answer-quality)
- [103: What trade-offs come with chunk size in a codebase index?](#103-what-trade-offs-come-with-chunk-size-in-a-codebase-index)
- [104: How would you measure whether codebase retrieval is good enough?](#104-how-would-you-measure-whether-codebase-retrieval-is-good-enough)
- [105: Describe the agent loop in Continue at a high level.](#105-describe-the-agent-loop-in-continue-at-a-high-level)
- [106: What can go wrong in a long agent loop?](#106-what-can-go-wrong-in-a-long-agent-loop)
- [107: What is prompt injection, and why does it matter for Continue?](#107-what-is-prompt-injection-and-why-does-it-matter-for-continue)
- [108: How do MCP tools change the security picture?](#108-how-do-mcp-tools-change-the-security-picture)
- [109: How would you design a secure approval policy for agent tools?](#109-how-would-you-design-a-secure-approval-policy-for-agent-tools)
- [110: How do you protect API keys used by Continue on a team?](#110-how-do-you-protect-api-keys-used-by-continue-on-a-team)
- [111: How would you design a pull request check for missing tests?](#111-how-would-you-design-a-pull-request-check-for-missing-tests)
- [112: What makes an AI check reliable on every pull request?](#112-what-makes-an-ai-check-reliable-on-every-pull-request)
- [113: How do you estimate the cost of checks across a large organization?](#113-how-do-you-estimate-the-cost-of-checks-across-a-large-organization)
- [114: How would you structure rules for a large company with many teams?](#114-how-would-you-structure-rules-for-a-large-company-with-many-teams)
- [115: What happens when two rules contradict each other?](#115-what-happens-when-two-rules-contradict-each-other)
- [116: How do you reduce hallucinated APIs in generated code?](#116-how-do-you-reduce-hallucinated-apis-in-generated-code)
- [117: How does autocomplete latency depend on the request design?](#117-how-does-autocomplete-latency-depend-on-the-request-design)
- [118: How would you choose models per role in a large setup?](#118-how-would-you-choose-models-per-role-in-a-large-setup)
- [119: How do you evaluate the quality of agent changes over time?](#119-how-do-you-evaluate-the-quality-of-agent-changes-over-time)
- [120: How do you run Continue checks against a branch before pushing?](#120-how-do-you-run-continue-checks-against-a-branch-before-pushing)
- [121: How would you handle a check that gives different answers on the same diff?](#121-how-would-you-handle-a-check-that-gives-different-answers-on-the-same-diff)
- [122: What does an architecture for a self hosted Continue setup look like?](#122-what-does-an-architecture-for-a-self-hosted-continue-setup-look-like)
- [123: How do you keep sensitive code out of hosted models?](#123-how-do-you-keep-sensitive-code-out-of-hosted-models)
- [124: How does Continue separate the IDE front end from its core logic?](#124-how-does-continue-separate-the-ide-front-end-from-its-core-logic)
- [125: How would you write a custom context provider?](#125-how-would-you-write-a-custom-context-provider)
- [126: How would you migrate a large team from config.json to config.yaml?](#126-how-would-you-migrate-a-large-team-from-configjson-to-configyaml)
- [127: What is a good approach for debugging slow or wrong agent behavior?](#127-what-is-a-good-approach-for-debugging-slow-or-wrong-agent-behavior)
- [128: How do you handle rate limits from a hosted provider?](#128-how-do-you-handle-rate-limits-from-a-hosted-provider)
- [129: How would you design observability for AI assistants in a team?](#129-how-would-you-design-observability-for-ai-assistants-in-a-team)
- [130: What are the risks of letting checks comment directly on pull requests?](#130-what-are-the-risks-of-letting-checks-comment-directly-on-pull-requests)
- [131: How would you handle a language the model is weak in?](#131-how-would-you-handle-a-language-the-model-is-weak-in)
- [132: How would you test a rule change before rolling it out?](#132-how-would-you-test-a-rule-change-before-rolling-it-out)
- [133: How do you ensure a Continue config works in CI, not only on laptops?](#133-how-do-you-ensure-a-continue-config-works-in-ci-not-only-on-laptops)
- [134: Describe a good way to run cn in a script with Node.js.](#134-describe-a-good-way-to-run-cn-in-a-script-with-nodejs)
- [135: What are the main differences between Continue and a fully managed AI reviewer?](#135-what-are-the-main-differences-between-continue-and-a-fully-managed-ai-reviewer)
- [136: How do you keep an AI assistant from making the codebase inconsistent?](#136-how-do-you-keep-an-ai-assistant-from-making-the-codebase-inconsistent)
- [137: How would you handle an incident where an agent deleted files?](#137-how-would-you-handle-an-incident-where-an-agent-deleted-files)
- [138: What is a sensible way to version and roll out config changes?](#138-what-is-a-sensible-way-to-version-and-roll-out-config-changes)
- [139: How does model choice affect the design of checks?](#139-how-does-model-choice-affect-the-design-of-checks)
- [140: How do you judge whether an agent is worth its cost for a team?](#140-how-do-you-judge-whether-an-agent-is-worth-its-cost-for-a-team)
- [141: How would you handle a monorepo with many languages in Continue?](#141-how-would-you-handle-a-monorepo-with-many-languages-in-continue)
- [142: What is the risk of relying on the codebase index for security reviews?](#142-what-is-the-risk-of-relying-on-the-codebase-index-for-security-reviews)
- [143: How would you write a rule that protects against unsafe SQL?](#143-how-would-you-write-a-rule-that-protects-against-unsafe-sql)
- [144: How should a team respond when the model gives a confident wrong answer?](#144-how-should-a-team-respond-when-the-model-gives-a-confident-wrong-answer)
- [145: What should be in an onboarding guide for Continue?](#145-what-should-be-in-an-onboarding-guide-for-continue)
- [146: How do you handle conflicting outputs from a check and a human reviewer?](#146-how-do-you-handle-conflicting-outputs-from-a-check-and-a-human-reviewer)
- [147: How would you design an offline setup for a field team?](#147-how-would-you-design-an-offline-setup-for-a-field-team)
- [148: What are the main limits of using Continue for large refactors?](#148-what-are-the-main-limits-of-using-continue-for-large-refactors)
- [149: How would you explain Continue's open source model to a manager who is worried about lock-in?](#149-how-would-you-explain-continues-open-source-model-to-a-manager-who-is-worried-about-lock-in)
- [150: What is your advice for someone who wants to contribute to Continue?](#150-what-is-your-advice-for-someone-who-wants-to-contribute-to-continue)

---

# Easy Questions (1-50)

## 1: What is Continue.dev?

Continue.dev is an open source AI code assistant. It runs inside your editor, as an extension for VS Code or JetBrains, and lets you chat with a language model, get tab completions, make edits to selected code and run agent tasks. You bring your own model, whether it is a hosted API or one running on your machine.

## 2: What does "continuous AI" mean in the context of Continue?

Continuous AI is the idea of running AI agents on every change, the same way teams run tests and linters in continuous integration. Continue supports this with checks that run on pull requests and report a pass or fail status. The goal is to catch problems and suggest fixes while code is being reviewed, not after it is merged.

## 3: Which editors does Continue support?

Continue ships extensions for Visual Studio Code and the JetBrains family of IDEs, such as IntelliJ IDEA and WebStorm. It also has a terminal tool, called `cn`, that runs in any shell. The extensions share the same configuration, so you can use one `config.yaml` file for all of them.

## 4: What is the chat panel used for?

The chat panel is where you ask questions about your code, ask for explanations or request changes in plain language. You can attach context to a message by typing `@` and picking a provider, such as a file, a folder or the diff of your current changes. Answers stream back into the panel and can include code blocks you can insert into a file.

## 5: What is tab autocomplete in Continue?

Tab autocomplete suggests code as you type, and you accept a suggestion with the Tab key. It needs a model that is fast and supports fill in the middle, which means it can use the code before and after your cursor. Autocomplete usually uses a small, quick model, while chat often uses a larger one.

## 6: What is inline edit mode?

Inline edit lets you select a piece of code, describe the change you want and see the result as a diff right in the file. You then accept or reject the change. It works well for small, focused changes like renaming a variable, adding error handling or converting a function to async.

## 7: What is Agent mode?

Agent mode lets the model take multi-step actions on its own. It can read files, search the codebase, edit files and run terminal commands, then check the result and keep going until the task is done. You still review the changes it makes and approve tool calls that need permission.

## 8: How does Plan mode differ from Agent mode?

Plan mode gives the model read-only tools, so it can explore the code and propose a plan without changing any files. Agent mode can make edits and run commands. Plan mode is a good first step for a large task, because you can review the plan before you let the agent act on it.

## 9: What is Chat mode in the IDE extension?

Chat mode is a conversation with no tools. The model can only answer from the messages and context you provide. It is the safest mode when you only want an explanation, a review of a snippet or a draft that you will apply yourself.

## 10: Where does Continue look for its main config file?

On macOS and Linux the main file is `~/.continue/config.yaml`. On Windows it is `%USERPROFILE%\.continue\config.yaml`. The first time you use Continue, it creates this file with sensible defaults, and you edit it from there to change models, context providers and other settings.

## 11: What is config.json and why should you not start with it?

`config.json` was the original configuration format. The docs now mark it as deprecated and point users to `config.yaml`. New setups should use YAML, and existing JSON setups can be moved over with the migration guide in the docs.

## 12: What does the schema field in config.yaml do?

The `schema` field names the version of the config format that the file follows. The current value is `v1`. Continue uses it to know how to read the rest of the file, so a new file should always include it.

```yaml
name: My Continue config
version: 1.0.0
schema: v1
```

## 13: What is a model entry in config.yaml?

A model entry describes one language model that Continue can use. It has a name you choose, a provider such as `anthropic` or `ollama`, and the model identifier that the provider expects. You can list several models and choose which one handles chat, autocomplete or edits.

## 14: Which model providers does Continue support?

Continue supports many providers, including Anthropic, OpenAI, Google Gemini, Mistral, Ollama, Amazon Bedrock, Azure OpenAI and DeepSeek, among others. The list changes over time, so check the Continue hub or the YAML reference for the exact provider names before you write a config.

## 15: What is Ollama and why do people use it with Continue?

Ollama is a tool that runs open models on your own computer. Pairing it with Continue lets you use a language model without sending your code to a hosted API. It is popular for private codebases and for offline work, though local models are usually smaller and slower than hosted ones.

## 16: How should you store API keys used in config.yaml?

Do not paste real API keys into a config file that you commit to git. Keep secrets in environment variables or in the secrets area of the Continue hub, then reference them from the config. This keeps keys out of your repository and makes it easier to rotate them.

## 17: What is a context provider?

A context provider is a source of extra information that Continue can add to a prompt. Examples include a single file, the current code selection, the codebase index, documentation pages and the output of a diff. You pull a provider into a message with `@`, or you configure it to always be available in the `context` section of the config.

## 18: What does the @file context provider do?

The `@file` provider lets you add any file from the workspace to your message. The model then sees that file's content along with your question. It is the simplest way to point the model at a specific file when you already know which one matters.

## 19: What does the @codebase context provider do?

The `@codebase` provider searches an index of your project and sends the most relevant chunks to the model. The index is built from your source files, so the model can answer questions about code it has not seen in the current chat. Continue builds the index locally, and it updates as the files change.

## 20: What is the @docs provider for?

The `@docs` provider adds content from documentation sites that you have indexed, such as a framework's official docs. It helps the model work with the exact API version you use, which reduces made-up method names. The docs guide should be checked for the current way to add documentation sources, as this area has changed.

## 21: What does the @diff provider contain?

The `@diff` provider sends the changes in your working tree to the model. It is useful for asking for a review of uncommitted work, a commit message or a summary of what changed. Because it sends only the diff, it keeps the prompt small.

## 22: What does the @folder provider do?

The `@folder` provider adds the contents of a folder to the prompt. It is handy when you want the model to look at a whole feature directory at once. Large folders can exceed the context window, so narrow the scope when the folder is big.

## 23: What is a rule in Continue?

A rule is an instruction that Continue adds to the model's system guidance for each request. Rules are the place to write things like coding standards, naming conventions or testing expectations. They keep the model's answers consistent without you retyping the same guidance in every chat.

## 24: Where do project rules usually live?

Project rules are stored in a `.continue/rules` folder inside the repository. Because the folder is part of the project, the rules are committed to git and shared with everyone who works on the code. Global rules can live in your home `.continue` folder for personal preferences.

## 25: What is a prompt file in Continue?

A prompt file is a markdown file with reusable instructions for a task, such as writing a unit test or reviewing a pull request. Its frontmatter can mark it as invokable, which turns it into a slash command you can run from chat. Prompt files are stored in the `.continue/prompts` folder.

## 26: How do you turn a prompt file into a slash command?

Add frontmatter to the top of the markdown file and set `invokable: true`. After that, the prompt shows up as a slash command in the chat. The body of the file becomes the instruction the model receives when you run the command.

```markdown
---
name: write-tests
description: Write unit tests for the selected code
invokable: true
---

Write unit tests for the selected code. Cover the happy path and the main error cases.
```

## 27: What is the cn command?

`cn` is the Continue command line tool. Run it in a project folder to open an interactive terminal session with the agent, or pass a prompt with `-p` to run one task without any interaction. The tool was still in alpha when these answers were written.

## 28: How do you install the cn CLI?

The CLI is published on npm as `@continuedev/cli`, so you install it with npm as a global package. After the install, run `cn` from a project folder. Check the install page in the docs for the current command, because installation steps can change between releases.

## 29: What is the Continue Hub?

The Continue Hub is a place to find and share ready-made configuration pieces, such as models, rules, prompts and context providers. You can pull these pieces into your own config instead of writing them by hand. It also stores secrets you want to reference from a config without placing them in a file.

## 30: What is a tool in Agent mode?

A tool is an action the agent can take, such as reading a file, searching the code, editing a file or running a shell command. The model decides when to call a tool, and Continue runs it and returns the result to the model. Tools are the reason Agent mode can do more than answer questions.

## 31: Does the agent ask for approval before it runs commands?

Yes, by default the agent asks for permission before it takes actions that change files or run commands. You can approve a single call or allow a tool for the session. Keeping approvals on is the safer choice when you work in a repository with important data.

## 32: What is the difference between autocomplete and chat?

Autocomplete predicts the next few lines as you type and runs on almost every keystroke, so it must be fast. Chat handles longer requests, takes a full message and may use many context providers. Teams often use a small model for autocomplete and a larger one for chat.

## 33: Why does the context window matter in Continue?

The context window is the amount of text a model can read in one request. Every file, folder and rule you attach uses part of it. If the context is too large, the model may ignore some of it or the request may fail, so attach only what the task needs.

## 34: What are roles in a model entry?

Roles tell Continue what a model is used for. Common roles include chat, edit, apply, autocomplete, embed and rerank. A single model can cover several roles, or you can assign different models to different roles, such as a fast one for autocomplete and a stronger one for chat.

## 35: What is an embedding model used for in Continue?

An embedding model turns code and text into numeric vectors that capture meaning. Continue uses these vectors to find relevant code for the `@codebase` provider. You need an embedding model for codebase search, and it can be a different model from the one that writes the answers.

## 36: Can Continue work without sending code to a third party?

Yes, if you run the model locally with a tool such as Ollama and set up a local embedding model. In that case your code stays on your machine. Hosted providers are easier to set up and usually more capable, but they receive the content you send.

## 37: How do you choose a model for Continue?

Start by thinking about the task. Autocomplete needs speed and fill in the middle support. Chat and agent work need strong reasoning and good tool use. Also consider cost, privacy rules and whether the model handles long context well.

## 38: What is the difference between a global and a project config?

A global config lives in your home folder and applies to every project. A project config lives in the repository, usually in a `.continue` folder, and applies only to that codebase. Project settings are a good way to share team conventions, while global settings hold personal choices.

## 39: What does the name field in config.yaml do?

The `name` field is a label for the config. It helps you tell configs apart, especially when you have several or pull in shared pieces from the hub. It does not change how models behave.

## 40: Can Continue run terminal commands?

In Agent mode, Continue can run shell commands as one of its tools, after you approve them. This lets the agent run a test suite, a build or a linter and read the output. Review each command before you approve it, because it runs with your own permissions.

## 41: What is an MCP server in the context of Continue?

MCP, the Model Context Protocol, is a standard way for tools to expose data and actions to AI assistants. Continue can connect to MCP servers, so Agent mode gets the tools those servers provide. Add only servers you trust, since their tools can run actions on your behalf.

## 42: What is the Continue checks feature?

Checks are AI agents that run on each pull request and report a status, similar to a test or lint job. Each check is a markdown file that describes what to look for. The docs describe how checks are set up, and they are a core part of Continue's continuous AI approach.

## 43: Why might a team pick Continue over a closed AI coding tool?

Continue is open source, so teams can read the code, self-host parts of the setup and change how it behaves. It lets you choose any model and keep your configuration in version control. These points matter for teams with strict privacy or vendor rules.

## 44: What license is Continue released under?

Continue is released under the Apache 2.0 license. That license allows commercial use, modification and redistribution, and it includes a patent grant. Check the repository's license file for the exact terms before you rely on them in a product.

## 45: Where does Continue store its codebase index?

The codebase index is stored on your machine rather than in the project, so it is not committed to git. It updates as files change. If search results look stale, check the codebase docs for how to force a rebuild.

## 46: What does the @problems context provider show?

The `@problems` provider adds the errors and warnings that your editor reports for the workspace to the prompt. You can ask the model to fix the problems it sees. It saves you from copying error messages by hand.

## 47: What do you do after the agent proposes changes?

Review the diff before you accept it. Check that the change matches the request, that it does not touch files it should not touch and that tests still pass. You can reject the whole change or just part of it, and then run your tests yourself.

## 48: What is the difference between a rule and a prompt?

A rule is background guidance that applies to many requests, such as a style guide. A prompt is a task you run on purpose, such as "write tests for this file" or "review this diff". Rules shape every answer, while prompts give the model a specific job.

## 49: Why should you write small, focused requests in Continue?

Small requests are easier for the model to get right and simpler for you to review. They also use less of the context window and cost less per call. When a task is big, break it into steps, use Plan mode first and then run Agent mode on each step.

## 50: How does Continue differ from a plain chat window in a browser?

Continue works inside your editor, so it can see your open files, your selection, your diff and your project index. It can also apply changes to files directly through inline edits and agent tools. A browser chat only sees what you paste, so Continue saves time on context and file changes.

# Moderate Questions (51-100)

## 51: How do you add a second model to config.yaml?

Add another entry under the `models` list with its own `name`, `provider`, and `model` values. Give each one roles that match its job. A common setup has one fast model for autocomplete and one stronger model for chat and edit.

```yaml
name: Team setup
version: 1.0.0
schema: v1
models:
  - name: Fast autocomplete
    provider: ollama
    model: qwen2.5-coder:1.5b
    roles:
      - autocomplete
  - name: Main chat
    provider: anthropic
    model: claude-sonnet-4-5
    roles:
      - chat
      - edit
```

## 52: How do you run a local model through Ollama in Continue?

Install Ollama, pull the model you want with `ollama pull`, and add a model entry with `provider: ollama`. The `model` value must match the name Ollama uses for that model. If the model does not respond, check that the Ollama server is running on the port the config expects.

## 53: How do you connect Continue to an OpenAI-compatible server?

Many tools, including local servers and gateways, expose an API that follows the OpenAI format. You point Continue at them by using the `openai` provider and setting the base URL to the server's address. This lets you use a self-hosted model without a dedicated provider entry.

## 54: What is a good way to set up embeddings for codebase search?

Add a model with the `embed` role. Running a local embedding model through Ollama is a common choice because it keeps the index private and costs nothing per call. Once the embedding model is set, the `@codebase` provider can search your project.

## 55: How do you limit what the codebase index covers?

Exclude folders that do not help the model, such as build output, vendored packages and generated files. Large unrelated folders make search slower and can push noise into the results. Check the codebase context docs for the current way to set exclusions, because the mechanism has changed over time.

## 56: How would you put shared context into every chat?

Add the provider to the `context` section of config.yaml. Each item in that list is a context provider that Continue loads for requests, so you do not need to type `@` each time. Use this for context the whole team needs, such as the diff or a docs source. Keep the list short, because every provider uses context window space.

```yaml
context:
  - provider: code
  - provider: diff
  - provider: folder
  - provider: codebase
```

## 57: What does a project rule file look like?

A rule is usually a markdown file in `.continue/rules`. Put the instruction in plain language, with short bullet points where possible. For example, you might say to use named exports, to avoid default exports and to write tests with the project's existing test runner.

## 58: How do you make rules apply only to certain files?

Scope rules with frontmatter that names the file patterns they apply to, so a rule about React components does not affect server code. Check the rules docs for the exact frontmatter fields, since the keys have changed in past releases. Scoped rules keep the prompt small and the advice relevant.

## 59: How do you share a prompt file with the whole team?

Commit the prompt file to `.continue/prompts` in the repository. Everyone who opens the project gets the same slash command. Describe the command's purpose in the description field, so people can find it in the list.

## 60: How do you write a good prompt file?

State the task, the input it works on and the output you expect. Mention the rules the team cares about, such as test style or error handling, and ask the model to say when it is unsure. Keep the prompt to one job, since a prompt that does many things gives mixed results.

## 61: How do you use the cn CLI for a quick one-off task?

Run `cn -p "your request"` from the project folder. The CLI runs the task once, prints the result and exits. This is useful in scripts or when you want a fast answer without opening the full interactive session.

## 62: What is the interactive TUI mode of cn?

Running `cn` with no prompt opens a terminal interface where you can chat with the agent, approve tool calls and review changes. It is a good fit for long tasks that need back and forth. The interface runs in your terminal, so you can keep it open next to your code.

## 63: How do you use cn in a git hook?

A pre-push or pre-commit hook can run `cn -p` with a prompt that reviews the staged diff for a specific problem, such as a missing test. Keep the hook fast and make it report issues without blocking work unless the team agrees to block. Many teams start with warnings and only then add a hard failure.

## 64: What is a check in Continue, and how is it set up?

A check is a markdown file in the `.continue/checks` folder that describes an agent's job, such as checking for security issues in changed code. Continue runs the check on each pull request and reports a green or red status. The check can also suggest a diff that fixes the issue. You commit the file, so the rule is tracked with the code.

## 65: What should a check file contain?

It should say what to look at, what counts as a failure and what to do when the check passes. Be specific about the scope, such as "only check changes to files under src/api". A clear check gives fewer false alarms than a vague one.

## 66: How do you make a check report only real problems?

Give the check narrow criteria, and tell it to skip style issues that a linter already catches. Test it on a few past pull requests, including ones that were fine, and see how often it flags them. Tune the wording until the noise is low enough that developers read the results.

## 67: How do you debug a config that does not load?

Start with the error in the extension's panel or the output log, because Continue reports most schema and syntax problems there. Check the YAML indentation, the `schema` value and the provider names. If it still fails, compare your file with the reference example in the docs.

## 68: Why would autocomplete feel slow, and how do you fix it?

Autocomplete is slow when the model is large, the server is far away or the machine is busy. Switch to a smaller model with fill in the middle support, or run a local model on the same machine. Check the latency of the model directly before you blame the editor.

## 69: What is fill in the middle, and why does autocomplete need it?

Fill in the middle is a way of training a model to write code between a prefix and a suffix. Autocomplete needs it because the code after the cursor affects the best completion. A model without this training can only continue the text before the cursor.

## 70: How do you keep API costs under control with Continue?

Use a small model for autocomplete, since it runs often. Keep chat context focused, avoid attaching whole folders and set spending limits with the provider. Track which roles and models use the most tokens, so you know where to cut.

## 71: What is the difference between editing and applying in Continue?

Edit takes a selection and an instruction, then proposes a change to that code. Apply takes a model's written answer, often from chat, and places the code into the right file. Some setups use a separate model for apply because it needs to be quick and accurate about the edit location.

## 72: How do you use Plan mode before a large refactor?

Ask Plan mode to read the relevant files and list the steps, the files to change and the risks. Review the plan and fix any gaps before you switch to Agent mode. Then run the agent one step at a time and run the tests after each step.

## 73: How do you handle agent edits that break the tests?

Ask the agent to run the test command, read the failure and fix it, while keeping the change inside the original scope. If it loops or drifts, stop and make the fix yourself. Limit the number of attempts, so a failing test does not cause a long series of unrelated edits.

## 74: How do you write a useful code review prompt?

Name the things you care about, such as security, error handling and test coverage. Give the model the diff, ask for findings with file and line references, and ask it to say when it is not sure. A prompt like this gives you a short list you can act on.

## 75: How does Continue handle workspace trust and file access?

The agent works with the files your editor can open in the current workspace. Treat it like any tool with your permissions: keep sensitive folders out of the workspace when you run agents, and read the approvals it asks for. Check the security docs for the current trust settings.

## 76: What should you consider when choosing a hosted provider?

Check the data retention policy, whether the provider trains on your inputs, the context window size and the price per token. Also consider rate limits and regional availability. Pick a provider that fits your team's privacy rules before you share any code.

## 77: How do you set up Continue for a monorepo?

Put a project config in the repository root, and use rules scoped to each package folder where needed. Use the codebase provider with the folder you work in, so the index does not mix unrelated packages. Keep shared rules at the root and package rules close to the code they cover.

## 78: How do you pass terminal output to the model in practice?

Copy the output you need into the chat, or ask an agent to run the command and read the output. Long logs should be trimmed to the relevant lines, since they fill the context fast. Explain the error in your own words too, so the model knows what you expect.

## 79: What is the best way to test a new model in Continue?

Run the same set of tasks with the old and new model, such as a bug fix, a refactor and a test writing task. Compare the diffs, the number of corrections you needed and the time taken. Keep the results in the team notes, so the choice is based on evidence.

## 80: How do you migrate a config.json file to config.yaml?

Use the migration guide in the docs, then move each setting into its YAML place. Models become entries in `models`, and context providers move into `context`. Test each model and provider after the move, since a field that was valid in JSON can be named differently in YAML.

## 81: How do you handle a model that gives wrong API names?

Attach the docs for the framework or library through the docs provider, so the model has the right reference. Add a rule that says to check the docs when unsure. Then verify the code by running it, because even good context does not guarantee correct output.

## 82: How do you keep team members on the same model setup?

Commit the project config, or the part of it that is shared, to the repository. Keep secrets out of the file, and have each person add their own keys in their environment or hub account. Review changes to the config like any other code change.

## 83: What is a Hub block?

A block is a reusable piece of config, such as a model, a rule or a context provider, published on the Continue Hub. You can add a block to your config and update it as the publisher ships changes. Blocks save time, but read them before you add them, since they can change how the agent behaves.

## 84: How do you give the agent access to an internal API spec?

Put the spec in the repository, such as an OpenAPI file, and add it to the docs provider or attach it with the file provider. Write a rule that says where to find the spec. This lets the agent write client code that matches the real API.

## 85: What is the difference between a chat context provider and a config context item?

A chat context provider is added to one message with `@`, so it only applies to that request. A config context item appears in the `context` list and is loaded for every request. Use the config list for context that matters to all work, and use `@` for the specific task at hand.

## 86: How would you test a prompt file before you share it?

Run it on a few real examples from the codebase, including easy ones and tricky ones. Check that the output follows the format and that the model does not invent facts. Share it with one or two teammates for feedback before you add it to the repo.

## 87: How do you make the agent follow project test commands?

Put the test command in a rule, such as "run `npm test` after each change". The agent then has the command in its guidance and can run it with the terminal tool. Update the rule when the command changes, so the agent does not use an old one.

## 88: What does a good check output look like?

A good check gives a clear pass or fail, a short reason and the file and line where the problem sits. If it suggests a diff, the diff should be small and easy to read. Developers are more likely to act on a check that explains itself.

## 89: How do you use Continue in pull request review without slowing merges?

Make checks run in parallel with other jobs, keep them focused and treat most of them as advice at first. Only make a check blocking after the team trusts its results. Track how often developers dismiss the output, and remove checks that rarely help.

## 90: When should you use local models with Continue?

Use local models when code is sensitive, when you need offline work or when you want to avoid per-call costs for simple tasks like autocomplete. Expect lower quality on hard tasks, and test the model on your own code before you rely on it.

## 91: How do you handle long running agent tasks?

Break the task into smaller goals and save progress in a file the agent can read, such as a notes file in the repo. Run the agent in the terminal so you can watch it and stop it. Start a fresh session for each goal, so old context does not crowd out the new work.

## 92: How do you add a custom slash command that runs a shell script?

A prompt file can ask the agent to run a script with the terminal tool, after you approve it. Keep the script in the repo and describe it in the prompt, so the agent knows what it does. Review the script first, since the agent runs it with your permissions.

## 93: What is the purpose of the description field in a prompt file?

The description tells you what the prompt does when it appears in the slash command list. It helps teammates pick the right command quickly. Write it as a short task statement, such as "Summarize the staged diff for a commit message".

## 94: How do you stop Continue from sending a secret file to a model?

Keep the secret files out of the workspace the agent can read, and do not attach them with a context provider. Add them to your ignore rules where supported, and check the docs for the current exclusion options. Rotate any key that has already been sent.

## 95: How do you use the diff provider for a commit message?

Attach `@diff` in chat and ask for a commit message in the team's format, such as Conventional Commits. Review the message and edit it before you commit. The model writes from the diff, so it should be accurate if the diff is clean.

## 96: What is the risk of giving an agent broad shell access?

A shell command can delete files, change git state or send data over the network. The model may misread a task and run something harmful. Approve commands one at a time, keep the agent in a clean branch and avoid running it with credentials you do not need.

## 97: How do you check whether a rule is working?

Ask a question that the rule should change, then see if the answer follows it. Try the same question with the rule off to compare. If the model ignores the rule, make it shorter and more specific.

## 98: How do you keep context windows small in long chats?

Start a new chat when the topic changes, and summarize the decisions so far in a short note. Remove attachments you no longer need. Long chats fill the window with old messages, which can lower answer quality.

## 99: What is a reasonable process for rolling out Continue to a team?

Start with a small group on a few repos, agree on shared rules and a config, and collect feedback on quality and cost. Write a short guide for the rest of the team. Expand once people trust the results, and keep the shared config in version control.

## 100: What is the most common mistake developers make with Continue?

A common mistake is to accept agent changes without reading them, or to attach too much context and then blame the model. Both lead to bad code and wasted time. Review each diff, keep requests focused and treat the model as a fast junior helper that still needs checking.

# Advanced Questions (101-150)

## 101: How does Continue find relevant code for a question?

The codebase index splits files into chunks and turns each chunk into an embedding vector. When you ask a question, the query is embedded too, and the closest chunks are retrieved. Results can then be reranked, so the most useful chunks come first before they fill the context window.

## 102: Why is retrieval quality the main limit on answer quality?

The model can only reason over what it is shown. If retrieval misses the function that holds the bug, the answer will be confident and wrong. Good chunking, sensible exclusions and an embedding model that fits the language all improve retrieval more than a bigger chat model does.

## 103: What trade-offs come with chunk size in a codebase index?

Small chunks give precise matches but lose surrounding context, such as the imports and the class they belong to. Large chunks keep context but waste space and match less precisely. Most teams test a few sizes against real questions and keep the one that gives the best answers.

## 104: How would you measure whether codebase retrieval is good enough?

Build a small set of questions with known answers in your repo, then record which files the retrieval returns. Count how often the right file appears in the top results. Track this over time, since changes to the index, the embedding model or exclusions can shift the results.

## 105: Describe the agent loop in Continue at a high level.

The model receives the request, the rules and the context, then returns either a text answer or a tool call. Continue runs the tool, adds the result to the conversation and sends it back to the model. The loop repeats until the model stops calling tools, and the user can approve or stop tool calls along the way.

## 106: What can go wrong in a long agent loop?

The agent can repeat the same tool call, drift away from the task or fill the context with old tool output. Each extra step also adds cost and time. Limits on steps, clear stop conditions in the prompt and short tool output all help keep the loop under control.

## 107: What is prompt injection, and why does it matter for Continue?

Prompt injection is when text in the content the model reads tries to give it new instructions. A README, a web page or a comment in a dependency could contain such text. The agent might then run a command or leak data, so treat repo content as untrusted input and keep approvals on.

## 108: How do MCP tools change the security picture?

Each MCP server adds tools that can read data or act on other systems, and the model chooses when to call them. A server with broad permissions gives the agent broad power. Vet servers before you connect them, give each one the smallest access it needs and log its calls.

## 109: How would you design a secure approval policy for agent tools?

Allow read-only tools freely, require approval for file writes and shell commands, and block network or deletion tools for unattended runs. Keep the policy in version control so changes are visible. Review the approval log periodically to spot patterns that need a tighter rule.

## 110: How do you protect API keys used by Continue on a team?

Store keys in a secrets manager or the Continue Hub's secrets area, and reference them by name from the config. Use separate keys for each person or service, so you can revoke one without breaking the rest. Set spending caps at the provider and watch for unusual usage.

## 111: How would you design a pull request check for missing tests?

Give the check a clear scope, such as changed source files without matching test changes. Tell it to ignore generated code and config files, and to report the file and function it wants tested. Start in advisory mode, measure the false positive rate and make it blocking only after the team trusts it.

## 112: What makes an AI check reliable on every pull request?

Reliability comes from narrow scope, stable prompts and a consistent output format. Pin the model version where the provider allows it, so results do not change without notice. Keep the check fast and cheap, since it runs on every push.

## 113: How do you estimate the cost of checks across a large organization?

Multiply the average tokens per check by the number of pull requests per day and the price per token of the chosen model. Add the cost of retries and of long diffs, which are often the biggest share. Set per repo limits and skip checks for trivial changes, like documentation edits.

## 114: How would you structure rules for a large company with many teams?

Keep company-wide rules, such as security and licensing policies, in a base config that every repo inherits. Put team and package rules close to the code they cover. Use clear names and owners for each rule file, so a conflict can be traced to its source.

## 115: What happens when two rules contradict each other?

The model has to choose, and it may pick either one or mix them in odd ways. Avoid contradictions by writing rules with a clear scope and by reviewing the rule set regularly. When you do find a conflict, merge the rules into one with a clear precedence.

## 116: How do you reduce hallucinated APIs in generated code?

Give the model the real docs through the docs provider, add the lockfile version to the context and require the agent to run the type checker or tests. Add a rule to look up unfamiliar functions in the docs before using them. Verification by running code beats any amount of prompt tuning.

## 117: How does autocomplete latency depend on the request design?

Autocomplete sends the text around the cursor, so a prompt with a lot of irrelevant context delays the first token. Trim the prefix and suffix to what matters, reuse results when the text has not changed and cancel requests the user has moved past. A nearby local model removes the network delay entirely.

## 118: How would you choose models per role in a large setup?

Assign a fast, low cost model to autocomplete, a stronger one to chat and edit and a dedicated embedding model for search. Measure each role separately with its own tasks, since a model that is best for chat may not be the best for tab completion. Revisit the choices when new models arrive.

## 119: How do you evaluate the quality of agent changes over time?

Keep a benchmark of past tasks with known good outcomes, such as a bug fix and a refactor. Run it when you change the model, the rules or the tools, and compare test pass rates and review time. Quality drift often shows up first as more review comments, so track those too.

## 120: How do you run Continue checks against a branch before pushing?

Run the CLI against the local diff with a check prompt, then fix what it finds before you open the pull request. This catches problems early and reduces noise on the pull request. Keep the local run and the pull request check on the same rule files, so their results match.

## 121: How would you handle a check that gives different answers on the same diff?

Non-determinism comes from the model, the sampling settings and the context order. Reduce it with a precise prompt, a fixed output format and a pinned model. If the answers still vary, treat the check as advisory and track the variance before making it blocking.

## 122: What does an architecture for a self hosted Continue setup look like?

Developers run the IDE extensions, which connect to a model gateway inside the company network. The gateway routes requests to a local model or a hosted provider with logging and access control. Embeddings and the index can stay on the developer machine, so source code does not leave the network.

## 123: How do you keep sensitive code out of hosted models?

Use a local or private model for files that are restricted, and block those paths from context providers. Add a policy check that refuses to attach files marked sensitive. Review the gateway logs to confirm the policy works in practice.

## 124: How does Continue separate the IDE front end from its core logic?

In general terms, the editor extension handles the interface, while the shared core handles configuration, model calls, indexing and tool execution. Both IDE extensions use the same config, which is why one YAML file can serve several editors. Check the contributor docs for the current layout, since the internals change.

## 125: How would you write a custom context provider?

Decide what data the provider supplies, how the user selects it and how its output is trimmed to fit the context window. Keep the output short, cache expensive lookups and make errors visible rather than silent. Test it with a few queries and confirm that the model uses the data it receives.

## 126: How would you migrate a large team from config.json to config.yaml?

Move one repository at a time, starting with a low risk team. Write a script or use the migration guide to convert the file, then test each model and provider. Keep the JSON file until the YAML config has been checked on real work, and document the mapping for others.

## 127: What is a good approach for debugging slow or wrong agent behavior?

Look at the full conversation, the tool calls and the context that was sent to the model. Check whether the rules were loaded and whether the right files were retrieved. Change one thing at a time, so you can see which change made the difference.

## 128: How do you handle rate limits from a hosted provider?

Spread work across models or keys, and set a sensible concurrency limit for checks that run in parallel. Retry with exponential backoff on rate limit errors, and show a clear message to the user when the limit is reached. Watch the usage dashboard to plan capacity.

## 129: How would you design observability for AI assistants in a team?

Log model name, token counts, latency, tool calls and check outcomes, without storing the full code if the policy forbids it. Build a dashboard that shows cost and pass rates per repo. Use the data to find rules that help and rules that add noise.

## 130: What are the risks of letting checks comment directly on pull requests?

Noisy or wrong comments make developers ignore the checks, and some teams will stop trusting the tool. A check with write access to comments can also be a target for injected instructions in the diff. Start with a status only, then add comments once the results are reliable.

## 131: How would you handle a language the model is weak in?

Add examples of good code in the repo, and write rules that point to the standard style guide. Use the docs provider for the language's standard library, and keep prompts short and literal. Measure the output with the language's own compiler and tests, not only by reading it.

## 132: How would you test a rule change before rolling it out?

Run the new rule against a set of past diffs, including ones that should pass and ones that should fail. Compare the results to the current rule and look for new false positives. Roll out to one repo first and watch the results for a few days.

## 133: How do you ensure a Continue config works in CI, not only on laptops?

Install the CLI in the CI image, pin its version, and run a small headless task such as a check against a known diff. Make the CI job fail when the config cannot load, so broken config is caught early. Keep model keys in the CI secret store.

## 134: Describe a good way to run cn in a script with Node.js.

Use `child_process` to call `cn` with the prompt as an argument, capture stdout and check the exit code. Handle timeouts so a stuck run does not block the pipeline. The example below shows the pattern.

```js
import { execFile } from "node:child_process";

function runReview(prompt, timeoutMs = 120000) {
  return new Promise((resolve, reject) => {
    execFile(
      "cn",
      ["-p", prompt],
      { timeout: timeoutMs },
      (err, stdout, stderr) => {
        if (err) {
          reject(new Error(stderr || err.message));
          return;
        }
        resolve(stdout.trim());
      },
    );
  });
}

const report = await runReview("Review the staged diff for missing tests.");
console.log(report);
```

## 135: What are the main differences between Continue and a fully managed AI reviewer?

Continue is open source and lets you pick the model, host the parts you need and keep the config in your repo. A managed reviewer usually needs less setup but gives you less control over the model and the data path. Teams with strict controls often prefer the open approach, while small teams may prefer the simpler one.

## 136: How do you keep an AI assistant from making the codebase inconsistent?

Use rules that describe the team's patterns, and add examples that show them. Require agent changes to pass lint, type checks and tests before merge. Review large generated changes with the same care as human code, and reject changes that add new patterns without discussion.

## 137: How would you handle an incident where an agent deleted files?

Stop the agent, restore the files from git and find the approval that allowed the command. Tighten the policy so that the command needs explicit approval or is blocked. Write a short review for the team and add the lesson to the rules, so the same mistake is less likely.

## 138: What is a sensible way to version and roll out config changes?

Keep the config in the repo, review changes in pull requests and tag releases of shared blocks. Roll out to a canary group first and keep the previous version ready for a quick revert. Record what changed and why in the commit message.

## 139: How does model choice affect the design of checks?

A small model is cheap and fast but may miss subtle bugs, so checks for those need a stronger model or a narrower scope. A stronger model costs more per run, so run it only on the files that matter. Match the model to the risk the check covers.

## 140: How do you judge whether an agent is worth its cost for a team?

Measure the time saved on real tasks, the number of defects it caught and the cost of its tokens. Subtract the time spent reviewing and fixing its mistakes. A positive number over several weeks is a good sign, while a short trial can mislead.

## 141: How would you handle a monorepo with many languages in Continue?

Set up scoped rules for each language, and use the codebase provider with the folder that matches the task. Keep the index focused on the parts of the repo that people actually work on. Use checks with language specific criteria, so a Python rule does not run against Go code.

## 142: What is the risk of relying on the codebase index for security reviews?

The index returns relevant chunks, not a complete view of the code, so it can miss a path that connects two distant files. A security review needs full call paths and data flow, which retrieval alone does not guarantee. Use the index to find starting points, and combine it with dedicated security tools and human review.

## 143: How would you write a rule that protects against unsafe SQL?

State that all queries must use parameters or the project's query builder, and forbid string concatenation with user input. Add an example of a safe query and an unsafe one. Back the rule with a check and a linter rule, since a prompt alone will not catch every case.

## 144: How should a team respond when the model gives a confident wrong answer?

Ask the model to show the code it relied on, then verify that code yourself. Record the failure in the team notes and update the rules or context that led to it. Treat the model as a helper that needs checking, never as the final authority.

## 145: What should be in an onboarding guide for Continue?

Explain how to install the extension and the CLI, where the config lives and which models are approved. Include the team's rules, the common prompts and the policy on sensitive code. Add a short section on how to report bad output, so the team can improve the setup.

## 146: How do you handle conflicting outputs from a check and a human reviewer?

The human reviewer has the final call, but the disagreement is useful data. Record the case, check whether the rule is too broad or the reviewer missed something, and update the rule or the review notes. Do not silence the check without a reason that the team agrees to.

## 147: How would you design an offline setup for a field team?

Pick a local model that fits the laptop's memory, preload the embedding model and sync the rules from the repo. Test the setup with the network off before the trip. Keep the expectations realistic, since local models are slower and less capable than hosted ones.

## 148: What are the main limits of using Continue for large refactors?

The context window limits how much code the model can hold at once, and the agent can miss references in files it did not read. Refactors across many modules need careful planning, tests and staged changes. Use Plan mode, split the work into small steps and run the full test suite after each one.

## 149: How would you explain Continue's open source model to a manager who is worried about lock-in?

Explain that the code is open source under Apache 2.0, so the team can inspect it and keep using it if the company behind it changes direction. The model is a separate choice, so the team can switch providers without changing the editor. The config in the repo is plain YAML and can move with the team.

## 150: What is your advice for someone who wants to contribute to Continue?

Read the contributor guide, pick a small issue and run the test suite before you change anything. Keep the pull request focused, and explain the behavior change in the description. Start a discussion in the project channels before you take on a large feature.
